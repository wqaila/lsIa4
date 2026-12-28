# 系统架构

本文描述主线语音系统（zjy13 + zjy14 + ESP32-S3）的分层、模块边界与数据流；
独立聊天系统 zjy9 与其他实验项目的说明见各自 README。

## 1. 总览

```text
┌──────────────┐   Wi-Fi / WebSocket（JSON 文本帧 + 二进制 PCM）   ┌───────────────────────────────┐
│  ESP32-S3    │◄──────────────────────────────────────────────────►│  zjy13 语音服务（电脑侧）        │
│  录音/显示/播放│                                                   │  设备接入 · 协议 · ASR · LLM    │
└──────────────┘                                                   │  对话编排 · 长期记忆 · 管理 API  │
                                                                   └───────────────┬───────────────┘
                                                                                   │ HTTP（只传文本，收 PCM）
                                                                                   ▼
                                                                   ┌───────────────────────────────┐
                                                                   │  zjy14 Custom Voice Engine     │
                                                                   │  CosyVoice3 · 流式 TTS          │
                                                                   │  角色/声音管理 · 历史 · Web 控制台 │
                                                                   └───────────────────────────────┘
```

- **zjy13**：完整产品侧。默认 WebSocket `:8765`，管理 API `:8766`；LLM 使用 OpenAI 兼容接口
  （默认 DeepSeek `deepseek-flash`，`thinking=disabled`）；ASR 默认 FunASR Paraformer（GPU），
  可切到独立 ASR 服务；TTS 通过 `TTS_BASE_URL` 指向 zjy13 自带引擎（`:50000`）或 zjy14（`:50001`）。
- **zjy14**：只负责「文字 → 声音」。CosyVoice3-0.5B-2512，FastAPI `:50001`，WSL2 + RTX 5070；
  提供合成、流式合成、角色/声音管理、历史与日志查询、系统状态与 Web 管理台。
- **zjy9**：独立系统（FastAPI + Android + 树莓派 + Web + RAG 记忆），不共用 zjy13 的会话/记忆库。

## 2. zjy13 分层

| 层 | 目录 / 模块 | 职责 |
|---|---|---|
| 设备接入 | `server/ws/server.py`、`states.py`、`audio.py`、`stream.py` | WebSocket 会话、状态机、二进制音频收发、轮次仲裁、乱序重排、抢话打断 |
| 协议 | `server/protocol/messages.py`、`stream.py` | JSON 消息定义、旧 12 字节帧与 v2 8 字节流式帧编解码 |
| ASR | `asr/engine.py`、`asr/transcribe.py`、`server/asr_service.py` | FunASR 离线/流式识别、音频归一化、独立 ASR 服务 |
| LLM | `server/llm/client.py`、`adapter.py`、`base.py` | OpenAI 兼容客户端、流式首字、超时/重试/代理回退、错误映射 |
| 对话编排 | `server/dialogue/session.py`、`character.py`、`guards.py`、`context_budget.py` | 角色卡加载、上下文预算、安全护栏、轮次编排 |
| 长期记忆 | `server/dialogue/memory_store.py`、`memory_extract.py`、`retrieval.py`、`embeddings.py` | 规则提取、去重/冲突/版本、三路检索 + RRF、时间衰减、预算注入 |
| TTS 客户端 | `server/tts/client.py`、`fillers.py` | 流式/非流式合成、分块节流、填充音、错误分类与重试 |
| 安全 | `server/security/device_tokens.py`、`admin_session.py`、`cost_guard.py` | 一机一令牌（哈希存储/吊销）、管理登录态、token 上限与熔断 |
| 固件 | `firmware/` | 自研 `zjy13_voice` 精简协议验证固件（ESP-IDF 5.5.5） |
| 工具 / 部署 | `tools/`、`scripts/`、`deploy/` | 模拟器、soak、记忆 CLI、烧录防呆、systemd 模板、备份/恢复/探活 |

## 3. 通信协议要点

完整定义见 [`../zjy13/docs/protocol.md`](../zjy13/docs/protocol.md) 与
[`../zjy13/docs/STREAMING-UPGRADE.md`](../zjy13/docs/STREAMING-UPGRADE.md)。

### 3.1 文本消息

JSON 文本帧承载会话控制、ASR 结果、LLM 文本、播放控制与错误；
典型流程：`session_start` → 音频上行 → `asr_final` → `llm_final` → 下行音频 → `playback_done` → `turn_done`。

### 3.2 二进制音频帧

- **旧版（整段上传）**：12 字节头（magic `0xA5` + 类型 + 长度 + CRC32 + `turn_id`），
  录音结束后服务端离线识别。服务端仍兼容。
- **v2 流式上行**：8 字节头

  | 偏移 | 长度 | 字段 | 说明 |
  |---:|---:|---|---|
  | 0 | 2 | `turn_id` | uint16，连接内自增（1~65535，0 保留） |
  | 2 | 2 | `seq` | 轮内包序号，从 0 起 |
  | 4 | 2 | `flags` | `0x0000` 普通块 / `0x0001` 尾包 FINAL |
  | 6 | 2 | `payload_len` | 负载字节数（≤3200，100ms @16k/16bit/mono） |
  | 8 | N | PCM | s16le |

- **下行音频**：12 字节头（magic/type/seq/`turn_id`/长度等）+ PCM；按播放进度节流发送。

### 3.3 收尾与打断

- 收尾三重兜底：FINAL 尾包 / `audio_end` / 静音超时（板载 3.0s，精简固件 0.9s）。
- 新轮首包立即取消旧轮 TTS、清空播放缓冲；设备侧先静音再采集，避免回声。
- 服务端对「有 start 没 end」的轮次记入 `logs/turns.jsonl`，供 soak 判定卡死。

## 4. 长期记忆

- **提取**：规则匹配显式句式（偏好/关系/共同经历），零额外模型延迟。
- **存储**：SQLite（`logs/memory.db`），同主题覆盖保留版本、软删除可恢复、按设备隔离。
- **检索**：BM25 + TF-IDF + 字符 1~3 gram 哈希嵌入三路召回，RRF 融合 + 同义词规范化 + 30 天时间衰减。
- **注入**：放在 user 消息中（不动 system 前缀），每轮 top 3、≤300 字，保住 prompt 缓存。
- **评测**：`eval/memory_cases.jsonl` 48 条手写集 + `tools/memory_eval.py`，CI 强制阈值。
- 详细说明见 [`../zjy13/docs/MEMORY.md`](../zjy13/docs/MEMORY.md) 与
  [`../zjy13/docs/MEMORY_EVAL.md`](../zjy13/docs/MEMORY_EVAL.md)。

## 5. zjy14 引擎

- 上游：CosyVoice3-0.5B-2512（WSL2 / RTX 5070 12GB）。
- 关键取舍：`precision=fp32`（实测 fp16 更慢、显存更高）；`speaker_cache` 开启；
  `token_hop_len` 每次调用重置以修复首包翻倍；长短句路由阈值 15 字。
- 流式：长句首包 5.36s → 1.48s；支持取消/背压/并发上限/队列超时。
- 能力边界：情绪指令实测无效，改走语速/音量/停顿 + LLM 用词（路线乙）。
- 详细说明见 [`../zjy14/docs/ACCEPTANCE_REPORT.md`](../zjy14/docs/ACCEPTANCE_REPORT.md)、
  [`../zjy14/docs/13_D1_EMOTION_VERDICT.md`](../zjy14/docs/13_D1_EMOTION_VERDICT.md)、
  [`../zjy14/docs/16_PHASE4_REPORT.md`](../zjy14/docs/16_PHASE4_REPORT.md)。

## 6. 部署与安全边界

- 默认只监听回环地址；对外监听需显式设置 `--host 0.0.0.0`（zjy13）或配置 `host` + `auth_token`（zjy14）。
- 设备令牌只存哈希、可吊销；管理 API 支持登录态；敏感字段日志脱敏。
- 生产化部署（Linux systemd、离线包、备份/恢复演练、暴露面检查）脚本在 `zjy13/deploy/`，
  但**尚未在 Linux 服务器实跑**。
- 公网暴露建议通过 HTTPS/隧道并启用认证；`zjy9` 的 Cloudflare Tunnel 仅作为示例配置。
