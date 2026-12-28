<div align="center">

# Isla2 · 次元萌盒

**一个围绕「二次元 AI 陪伴」展开的个人技术项目集合**

从产品方案、本地 LLM 聊天系统、角色语音克隆，到 ESP32-S3 硬件端的实时语音交互

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-5.5-E7352C?logo=espressif&logoColor=white)
![Android](https://img.shields.io/badge/Android-Kotlin%20%2B%20Compose-3DDC84?logo=android&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-12.8-76B900?logo=nvidia&logoColor=white)
![License](https://img.shields.io/badge/License-MIT%20%2B%20%E8%A7%92%E8%89%B2%E7%89%88%E6%9D%83%E5%A3%B0%E6%98%8E-e88bb5)

</div>

> 本仓库是项目的**公开展示快照**：只包含可公开的源码、技术文档与脱敏后的测试记录。
> 模型权重、API Key、Wi-Fi 凭据、Cookie、角色语音/美术素材、训练语料、第三方固件源码与原始测试产物**均不随仓库分发**。
> 完整说明见 [公开范围](#-公开范围与不包含的内容) 与 [`docs/THIRD_PARTY_AND_COPYRIGHT.md`](docs/THIRD_PARTY_AND_COPYRIGHT.md)。

---

## 📖 这是什么

这是一份持续约半年的个人开发记录（2026-07 起，开发过程中使用了 AI 编程助手协作）。
目标很具体：**让一个动漫角色活在一块小屏幕上** —— 能听、能说、有声音、有性格。

围绕这个目标拆出了 12 个子项目，覆盖产品方案、数据采集、模型微调、本地推理、聊天系统、
语音引擎与 ESP32-S3 端侧交互：

```text
想法/方案  →  本地大模型  →  角色人设  →  声音克隆  →  硬件端交互
 zjy2/zjy12    zjy6/zjy7/zjy8    zjy9      zjy10/zjy13      zjy11/zjy13
                                              └→ zjy14（引擎升级）
```

**主线已跑通**：ESP32-S3 开发板接入局域网，长按说话，经本地 ASR、云端 LLM 与本地 TTS
返回角色语音；服务端、协议、固件与测试文档均有留存。
同时保留了完整的**失败、误判与未完成项**记录（见 [当前边界](#-当前边界与未完成项)）。

---

## 🚦 现状速览

| 问题 | 答案（口径见下文） |
|---|---|
| 现在能玩吗？ | 主线链路已跑通：板子烧录对应固件后，长按说话即可；但 2026-12-18/21 真机 20 轮中 10 轮 ASR 为空，真人近场 20/20 验收（S1-1）仍待做 |
| 声音是谁的？ | 演示角色使用 CosyVoice3 零样本克隆音色；参考音频**不在本仓库**，请使用你有权使用的素材 |
| 一轮对话多久？ | **首块音频就绪约 1.7 秒**（流式 TTS 首块 1685~1710ms，不等于整轮）；电脑终端整轮约 4~5 秒；11-30 真机 20 轮整轮 P50 19.1s（含录音与整段播放） |
| 情绪控制能用吗？ | **不能**。实测 CosyVoice3-0.5B 的情绪指令无效，已改走语速/音量/停顿 + LLM 用词的路线 |
| 需要什么硬件？ | ESP32-S3-Touch-LCD-1.85B + 一台带 NVIDIA 显卡的电脑（实测 RTX 5070 12GB） |
| 测试现在多少？ | 完整工作区：zjy13 两套环境 **925 / 935 passed**（2026-12-21）；zjy14 **602** 项；zjy9 7/7 离线脚本通过。公开展示快照：zjy13 **857 passed / 68 skipped**（依赖未分发素材/上游固件的用例自动跳过） |
| 验收全部通过了吗？ | 没有。153 项台账为 **14 PASS / 0 FAIL / 22 BLOCKED / 117 NOT_RUN**；`E2E-01` 仍为 `BLOCKED` |

> ⚠️ 两个口径不要混用：**板子真实链路约 1.7 秒**指首块音频就绪/首响应，
> **电脑终端闭环约 4~5 秒**是另一条链路。引用时请带限定词。

---

## 🗂 项目一览

| # | 项目 | 定位 | 技术栈 | 状态 |
|:-:|---|---|---|:-:|
| 1 | [`zjy2`](zjy2/) | **次元萌盒** · 桌面级 AI 硬件产品方案 | 产品文档 + 计算器示例 | 📝 方案 |
| 2 | [`zjy5`](zjy5/) | **B站下载器 + 视频台词识别** | Python / yt-dlp / Playwright / Whisper / PaddleOCR | ✅ 可用 |
| 3 | [`zjy6`](zjy6/) | **Qwen 多端本地部署** | Android(Kotlin+JNI) / llama.cpp | ⚠️ 部分 |
| 4 | [`zjy7`](zjy7/) | **角色 LoRA 微调流水线** | transformers / peft / Qwen2.5-7B | ✅ 流水线完整（数据未随仓库分发） |
| 5 | [`zjy8`](zjy8/) | **PC 本地推理 + 手机远程调用** | Python / llama-server / Ollama | ✅ 可用 |
| 6 | [`zjy9`](zjy9/) | **AI 聊天系统**（独立完整系统） | FastAPI + Android + 树莓派 + Web + RAG | ✅ 功能最完整 |
| 7 | [`zjy10`](zjy10/) | **Anime Voice Lab** · 角色声线复刻规划 | 文档 / GPT-SoVITS | 📝 规划 |
| 8 | [`zjy11`](zjy11/) | **ESP32-S3 云端角色对话原型** | Python 网关 / ESP-IDF | ⚠️ 网关可用；固件已烧录，M1/M2 未验收 |
| 9 | [`zjy12`](zjy12/) | **设计决策台账 + LLM 基准** | 文档 / 标准库 bench | ✅ 文档 + 基准 |
| 10 | [`zjy13`](zjy13/) | **ESP32-S3 语音交互系统**（主线） | FunASR + DeepSeek + CosyVoice3 + ESP-IDF | ✅ 链路已通；S1-1 待验收 |
| 11 | [`zjy14`](zjy14/) | **Custom Voice Engine** · zjy13 的引擎升级 | CosyVoice3 + FastAPI + React（WSL2） | ✅ 真机在环 |
| 12 | `yuanma` | 原厂固件源码（板上运行的 `ai_pet_badge`） | ESP-IDF 5.5.5 / LVGL | 🚫 未随展示仓库分发，见 [`docs/BOARD_FIRMWARE.md`](docs/BOARD_FIRMWARE.md) |

状态图例：✅ 可运行 · ⚠️ 部分可用 · 📝 仅文档 · 🚫 未包含

> **zjy13 与 zjy14 的关系**：zjy13 是完整产品（设备接入、ASR、LLM、对话编排、记忆、音频收发），
> zjy14 只负责「文字 → 声音」。两者通过 HTTP 解耦，切换只需改 `TTS_BASE_URL`。

---

## 🏗 系统架构

```mermaid
flowchart LR
    ESP["ESP32-S3 设备<br/>录音 · 显示 · 播放"] <-->|"Wi-Fi / WebSocket<br/>JSON + 二进制 PCM"| Z13["zjy13 语音服务<br/>设备接入 · 协议 · ASR · LLM<br/>对话编排 · 长期记忆"]
    Z13 -->|"HTTP（文本 → PCM）"| Z14["zjy14 Custom Voice Engine<br/>CosyVoice3 · 流式 TTS<br/>角色/声音管理 · Web 控制台"]
    Z13 -->|"HTTPS"| LLM["DeepSeek API<br/>deepseek-flash"]
    Z14 --> GPU["RTX 5070 12GB / WSL2"]
    Z13 --> ASR["FunASR Paraformer<br/>离线 / 流式 ASR"]
```

更完整的分层说明、协议与模块边界见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)，
通信细节见 [`zjy13/docs/protocol.md`](zjy13/docs/protocol.md) 与
[`zjy13/docs/STREAMING-UPGRADE.md`](zjy13/docs/STREAMING-UPGRADE.md)。

### 主线关键设计

- **流式音频上行 v2**：8 字节帧头（`turn_id`/`seq`/`flags`/`payload_len`）+ 100ms 小包，
  端侧自增轮次号，按下即传；服务端做轮次仲裁、有界队列乱序重排、可替换推理后端。
- **三层收尾兜底**：FINAL 尾包 / `audio_end` / 静音超时，避免「有 start 没 end」的悬挂轮次。
- **抢话打断**：新轮首包立即切断旧轮 TTS 并清播放缓冲，设备侧先静音后采集防回声。
- **流式 TTS 与分块节流**：长句首块 5.36s → 1.48s；下行音频按播放进度节流，填充音也跟随播放进度。
- **长期记忆**：规则提取 → 去重/冲突/版本 → BM25 + TF-IDF + 哈希 n-gram 三路 RRF →
  时间衰减 → 预算控制；注入放在 user 消息中，保住 prompt 前缀缓存。
- **安全治理**：一机一令牌（只存哈希、可吊销）、管理 API 登录态、token 上限/熔断、
  记忆导出与彻底删除；均默认关闭，启用方式见 `zjy13/.env.example`。

---

## 📊 实测指标（均带口径）

> 数据来自不同日期、不同批次与不同样本，**不可直接横比**。详细来源与边界见
> [`docs/testing/次元星徽_技术与性能参数实测报告_2026-12-17.md`](docs/testing/次元星徽_技术与性能参数实测报告_2026-12-17.md)
> 与 [`zjy13/docs/model-selection.md`](zjy13/docs/model-selection.md)、
> [`zjy14/docs/ACCEPTANCE_REPORT.md`](zjy14/docs/ACCEPTANCE_REPORT.md)。

| 环节 | 实测结果 | 条件 / 边界 |
|---|---|---|
| ASR 识别 | RTF **0.009~0.01**；100 次稳态 infer P50 57.2ms / P95 67.0ms | RTX 5070；FunASR 1.4.16；Paraformer-large；同一 5.547s 官方样例；内容多样性/CER 未测 |
| LLM 首字延迟 | **646ms** 均值，P95 **984ms**；总耗时 996ms | deepseek-flash，thinking=disabled，N=15，2026-10-23 |
| TTS 合成 | RTF **0.62~0.70**（30min 压测中位 0.654）；峰值显存 3528MB | CosyVoice3-0.5B-2512；WSL2 / RTX 5070；30min 596 轮 0 失败为 **PC/WSL 引擎压测，非真机** |
| 流式 TTS 首块 | 5106ms → **1685ms**（34 字 / 8.08s 音频） | TTS 首块延迟，不是整轮端到端 |
| 板端首块音频 | **1685~1710ms**（约 1.7s） | 真实 TTS + 协议编解码回放；整轮真机 P50 19.1s（11-30 基线） |
| 流式 ASR 主机验证 | 7 条非空 `asr_partial`，`asr_final` 正确；首 partial ≈1.95s | 主机侧 + 协议模拟；不是真机整机 |
| 记忆评测 | 48 条手写集：提取 P/R 100%，Recall@1/@3 100%，MRR 1.000 | 手写评测集，非真实分布 |
| 单元测试 | 完整工作区 zjy13 **925 / 935 passed**；zjy14 **602** 项；zjy9 7/7 离线脚本 | 2026-12-21 口径；zjy14 新增 3 项未在 WSL 重跑；公开快照中 zjy13 为 857 passed / 68 skipped |
| 真机 12-18/21 复测 | 5 轮短测 5/5 收尾；20 轮均有 `end`、0 断线/悬挂；**10 轮 ASR 为空** | `E2E-01` 仍 `BLOCKED`；S1-1 真人 20/20 待做 |

---

## 🧩 重点看什么

- **[`zjy13`](zjy13/README.md)** —— 端到端语音交互主线：WebSocket 协议、流式上行、ASR/LLM/TTS 编排、
  记忆系统、固件、部署脚本与 925+ 测试。
- **[`zjy14`](zjy14/README.md)** —— CosyVoice3 引擎升级：流式 TTS、显存优化、角色/声音管理、
  12 页 React 控制台、一键启动器与 602 项测试。
- **[`zjy9`](zjy9/README.md)** —— 独立完整聊天系统：FastAPI 服务端、Android 客户端、树莓派客户端、
  Web 面板、RAG 双后端、分层记忆、情感引擎。
- **[`zjy11`](zjy11/README.md)** —— ESP32-S3 云端对话文字原型：Python 网关 + ESP-IDF 固件骨架 + 设备令牌边界。
- **[`zjy5`](zjy5/README.md)** —— B站字幕收割/下载 + Whisper/PaddleOCR 台词识别工具链。
- **[`zjy7`](zjy7/README.md) / [`zjy8`](zjy8/README.md) / [`zjy6`](zjy6/README.md)** —— LoRA 微调流水线、
  本地 GGUF 推理服务与 Android 端多端部署实验。
- **[`zjy12`](zjy12/README.md)** —— 设计决策台账与 LLM 基准脚本。
- **[`docs/ENGINEERING_NOTES.md`](docs/ENGINEERING_NOTES.md)** —— 几个真实故障的排查复盘
  （I2S `set_fmt` 关 TX、WiFi 省电导致上行挂起、分片重组、静音幻觉、填充音连发等）。

---

## 📚 文档索引

| 文档 | 内容 |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 系统架构、模块边界与数据流 |
| [`docs/ENGINEERING_NOTES.md`](docs/ENGINEERING_NOTES.md) | 工程复盘：真实故障、根因与修复 |
| [`docs/LIMITATIONS_AND_ROADMAP.md`](docs/LIMITATIONS_AND_ROADMAP.md) | 当前边界、未验证项与后续计划 |
| [`docs/BOARD_FIRMWARE.md`](docs/BOARD_FIRMWARE.md) | 固件关系说明（为何 `yuanma` 上游工程未随仓库分发） |
| [`docs/THIRD_PARTY_AND_COPYRIGHT.md`](docs/THIRD_PARTY_AND_COPYRIGHT.md) | 第三方组件、角色版权与使用边界 |
| [`docs/testing/次元星徽_技术与性能参数实测报告_2026-12-17.md`](docs/testing/次元星徽_技术与性能参数实测报告_2026-12-17.md) | 153 项测试台账、实测数据与未完成项（更新至 2026-12-21） |
| [`docs/testing/次元星徽_技术与性能参数测试方案.md`](docs/testing/次元星徽_技术与性能参数测试方案.md) | 主机/板卡/模型/整机测试方案 |
| [`docs/版本迭代史.md`](docs/版本迭代史.md) | 1.0.0 → 4.19.0 的版本与里程碑记录 |
| [`docs/项目后续开发计划_修订版.md`](docs/项目后续开发计划_修订版.md) | 当前状态、优先级与验收边界（2026-12-21 复核） |
| [`zjy13/docs/`](zjy13/docs/README.md) | zjy13 的 41 篇技术文档索引（协议、固件、记忆、ASR/TTS、故障复盘） |
| [`zjy14/docs/`](zjy14/docs/) | zjy14 的 36 篇技术文档（音色诊断、情绪否证、Phase 报告、部署与排障） |
| [`docs/README.md`](docs/README.md) | 公开文档目录说明 |

---

## 🚀 快速开始（主线）

> 以下命令沿用原开发环境的路径 `D:\xiangmudaima`（WSL 下为 `/mnt/d/xiangmudaima`）；
> 克隆到其他位置时请按实际路径调整。**模型权重、参考音频、真实密钥均需自备**。

1. **准备环境**
   - Windows + WSL2（Ubuntu 24.04）、Python 3.11、Node.js（前端）、NVIDIA GPU + CUDA 12.8（RTX 5070 实测）。
   - ESP-IDF **5.5.5**（固件构建）。
2. **配置密钥**
   ```powershell
   cd zjy13
   Copy-Item .env.example .env
   notepad .env   # 填写 LLM_BASE_URL / LLM_API_KEY，按需修改 TTS_BASE_URL
   ```
   `.env` 已被 `.gitignore` 排除；**不要把真实 Key 提交到仓库**。
3. **准备模型**
   - ASR：FunASR Paraformer-large（离线 / streaming，模型文件需自行下载）。
   - TTS：CosyVoice3-0.5B-2512（WSL2，模型与上游仓库需自行准备）。
   - 参考音频：使用你有权使用的音色素材，放到 `zjy13/server/characters/voices/<voice_id>/`。
4. **启动**
   - zjy13：`zjy13\一键启动.bat` 或 `scripts/start_all.ps1`；
   - zjy14：`zjy14\scripts\start_web.ps1 -OpenBrowser` 或 `一键启动网页.bat`；
   - 细节与排障见 [`zjy13/README.md`](zjy13/README.md)、[`zjy14/README.md`](zjy14/README.md)。
5. **测试**
   ```powershell
   cd zjy13
   .\.venv\Scripts\python.exe -m pytest tests -q
   ```

其他子项目（zjy5 / zjy7 / zjy9 / zjy11 等）的启动方式见各自 README。

---

## 📦 公开范围与不包含的内容

为控制体积并避免泄露隐私/版权素材，本展示仓库**不包含**：

| 类别 | 说明 |
|---|---|
| 密钥与凭据 | `.env`、API Key、设备令牌库、Wi-Fi SSID/密码、`wifi_config.h`、`runtime_config.json` |
| 登录 Cookie | `bilibili_cookies.txt` 及其备份（B站登录凭据，永不入库） |
| 模型权重 | `*.gguf`、`*.safetensors`、`*.pt`、`*.onnx`、`models/` 等 |
| 角色语音素材 | 参考音频 `ref_*.wav`、参考文本、由克隆音色生成的填充音 `filler_*.pcm`、试听音频 |
| 角色美术与动画 | 角色截图、精灵图、`yuanma/*.mp4` 动画源视频、演示 PPT/PDF |
| 训练语料 | `zjy7/train_data.json`、`zjy8/train_data.json`、`zjy8/10.txt` 等角色对话/剧本数据 |
| 第三方/上游固件 | `yuanma/AI-Pet-Badge-main` 原厂固件工程与资源（版权归属与许可需单独确认） |
| 原始测试产物 | `artifacts/` 下的日志、数据库、串口记录、截图、固件二进制 |
| 内部资料 | 代码审查报告、修复台账、年度总结 PPT、个人审查报告、内部规划草稿、`zjy14/probe/` 等一次性探针脚本 |
| 运行时数据 | 数据库、日志、会话/记忆记录、下载缓存、虚拟环境、构建产物 |

> 完整筛选依据与排除清单见仓库外的《公开文件与信息筛选报告》（由维护者保留）。
> 仓库中所有示例 IP、路径、MAC 均为占位值；`asr_example.wav` 为 ModelScope/FunASR 官方示例音频（见版权说明）。

---

## ⚠️ 当前边界与未完成项

- `E2E-01`（真机语音整机验收）仍为 `BLOCKED`：12-18/21 真机 20 轮中 10 轮 ASR 为空，
  缺少真人近场 20/20 与外录可听验证（S1-1）。
- S1-3 抢话打断真机时序、30 分钟真机长跑、24h 长跑、Linux 部署实跑、多设备并发均未验证。
- 153 项台账中 117 项 `NOT_RUN`、22 项 `BLOCKED`；**0 FAIL ≠ 全量通过**。
- 情绪指令对 CosyVoice3-0.5B **无效**；已改走语速/音量/停顿与 LLM 用词。
- 仅有一个角色音色素材，跨角色不串音色未验证；音色相似度与听感仍有差距。
- 仓库中的 `D:\xiangmudaima`、`/mnt/d/xiangmudaima`、`192.168.x.x` 等为原开发环境示例，
  部署时请按实际环境修改。

---

## 🤝 说明与致谢

- 本项目为个人学习与技术研究项目，**不得用于商业用途**；开发与文档整理过程中使用了 AI 编程助手协作。
- 感谢 FunASR、CosyVoice、DeepSeek、Qwen、llama.cpp、Waveshare ESP32-S3-Touch-LCD-1.85B BSP、
  ModelScope、PaddleOCR、Whisper 等开源项目与硬件厂商提供的工具与资料。
- 角色名称、形象、语音素材等版权归原权利方所有，不在 MIT 许可证授权范围内，详见
  [`LICENSE`](LICENSE) 与 [`docs/THIRD_PARTY_AND_COPYRIGHT.md`](docs/THIRD_PARTY_AND_COPYRIGHT.md)。

<div align="center">

**如果这个项目对你有启发，欢迎点个 ⭐ Star**

<sub>本项目仅供学习交流，涉及的游戏角色版权归原权利方所有</sub>

</div>
