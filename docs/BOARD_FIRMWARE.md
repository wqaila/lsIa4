# 板载固件说明

板子上实际运行过两套固件，容易混淆：

| 工程 | 位置 | 状态 | 是否在本展示仓库 |
|---|---|---|---|
| `zjy13_voice`（精简协议验证固件） | [`../zjy13/firmware/`](../zjy13/firmware/) | 完成流式上行 v2 改造与静态/协议验证，**未上板** | ✅ 已包含（自研代码） |
| `ai_pet_badge`（带屏幕动画/仪表盘的完整固件） | 原开发工作区 `yuanma/AI-Pet-Badge-main/firmware/ai_pet_badge` | 实际烧录并用于真机联调 | 🚫 **未随仓库分发** |

## 为什么 `yuanma` 上游工程不在公开仓库

`yuanma/AI-Pet-Badge-main` 是开发板配套的上游固件工程，包含：

- 上游自研/提供的固件源码与板级组件；
- 角色动画源视频（`walk.mp4` / `jump.mp4` / `Sit.mp4`）与生成的精灵图素材；
- 角色截图、字体与第三方素材；
- 上游文档与构建脚本。

其中角色形象/动画、部分素材与上游代码的版权/许可归属需要单独确认，且部分文件可能包含原设备
网络配置。**为避免再分发第三方/受版权保护的素材，本展示仓库不包含 `yuanma/` 目录**。
本仓库只包含自研的 `zjy13/firmware/`（协议验证固件）与相关协议、驱动说明。

## 两套固件的关键差异

| 项 | `zjy13/firmware`（zjy13_voice） | `yuanma/.../ai_pet_badge` |
|---|---|---|
| 定位 | 精简协议验证固件 | 完整产品固件（动画/仪表盘/IMU/SD/语音客户端） |
| 分区表 | `factory @ 0x10000`，4MB | `factory @ 0x20000`，9MB |
| 烧录产物 | 约 974KB | 约 8.7MB |
| 是否上板 | 未上板 | 已烧录并用于真机联调 |
| 本仓库 | 包含源码 | 不包含 |

> ⚠️ **两套固件的分区表不同，不能混用 `flash_args`**。用错工程烧录会被 `flash_firmware.ps1`
> 的分区表比对拒绝（`0x10000` vs `0x20000`）。

## 语音客户端与协议

两套固件共用 [`../zjy13/docs/protocol.md`](../zjy13/docs/protocol.md) 定义的 WebSocket 协议。
完整固件的语音改动位于 `voice_client.c`（流式上行 v2、发送超时、单声道上行、播放缓冲等）；
相关设计与踩坑见：

- [`../zjy13/docs/STREAMING-UPGRADE.md`](../zjy13/docs/STREAMING-UPGRADE.md)
- [`../zjy13/docs/firmware.md`](../zjy13/docs/firmware.md)
- [`../zjy13/docs/FAULT-blackout-and-playback.md`](../zjy13/docs/FAULT-blackout-and-playback.md)
- [`../zjy13/docs/WORKLOG-2026-12-04.md`](../zjy13/docs/WORKLOG-2026-12-04.md)

## 构建与烧录（zjy13/firmware）

```powershell
# 需要 ESP-IDF 5.5.5
cd zjy13\firmware
idf.py build
# 烧录前先用脚本比对分区表，避免与 ai_pet_badge 混刷
..\scripts\flash_firmware.ps1 -Project . -Port COM7 -DryRun
```

Wi-Fi SSID/密码与服务端地址通过 `Kconfig.projbuild` 或运行时 NVS 配置，**不要硬编码进仓库**。
