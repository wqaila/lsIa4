# 文档目录

本目录存放跨项目的架构说明、实测记录与公开文档。各子项目的详细文档仍保留在各自目录下。

| 文档 | 内容 |
|---|---|
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | 系统架构、模块边界、数据流与关键设计 |
| [`ENGINEERING_NOTES.md`](ENGINEERING_NOTES.md) | 真实故障复盘：根因、修复与工程教训 |
| [`LIMITATIONS_AND_ROADMAP.md`](LIMITATIONS_AND_ROADMAP.md) | 当前边界、未验证项与后续计划 |
| [`BOARD_FIRMWARE.md`](BOARD_FIRMWARE.md) | 板载固件与 `zjy13/firmware` 的关系；上游工程为何未分发 |
| [`THIRD_PARTY_AND_COPYRIGHT.md`](THIRD_PARTY_AND_COPYRIGHT.md) | 第三方组件、角色版权与使用边界 |
| [`版本迭代史.md`](版本迭代史.md) | 1.0.0 → 4.19.0 的版本与里程碑记录（含 12-18/12-21 未发版进展） |
| [`项目后续开发计划_修订版.md`](项目后续开发计划_修订版.md) | 当前状态、优先级与验收边界（2026-12-21 复核） |
| [`30_DAILY_SUMMARY_2026-11-19.md`](30_DAILY_SUMMARY_2026-11-19.md) | 2026-11-19 当日总结：真机联调闭环 + 4 个 P0 静默失效修复 |
| [`31_DAILY_SUMMARY_2026-11-30.md`](31_DAILY_SUMMARY_2026-11-30.md) | 2026-11-30 ~ 12-01 当日总结：连续多轮基线、长期记忆、检索与评测 |
| [`testing/次元星徽_技术与性能参数实测报告_2026-12-17.md`](testing/次元星徽_技术与性能参数实测报告_2026-12-17.md) | 153 项测试台账、ASR/TTS/LLM/记忆/真机实测与未完成项（更新至 2026-12-21） |
| [`testing/次元星徽_技术与性能参数测试方案.md`](testing/次元星徽_技术与性能参数测试方案.md) | 主机、板卡、模型、整机、并发与稳定性测试方案 |
| [`testing/测试用例与结果台账.csv`](testing/测试用例与结果台账.csv) | 153 项用例台账（机器可读） |
| [`testing/模型参数登记表.csv`](testing/模型参数登记表.csv) / [`testing/硬件参数登记表.csv`](testing/硬件参数登记表.csv) | 参数登记表 |
| [`testing/测试报告模板.md`](testing/测试报告模板.md) | 测试记录模板 |

## 子项目文档入口

- zjy13（41 篇技术文档）：[`../zjy13/docs/README.md`](../zjy13/docs/README.md)
- zjy14（36 篇技术文档）：[`../zjy14/docs/`](../zjy14/docs/)
- zjy11：[`../zjy11/README.md`](../zjy11/README.md)、[`../zjy11/RUNNING.md`](../zjy11/RUNNING.md)
- zjy9：[`../zjy9/README.md`](../zjy9/README.md)
- zjy5：[`../zjy5/README.md`](../zjy5/README.md)、[`../zjy5/bilibili_downloader/README.md`](../zjy5/bilibili_downloader/README.md)、[`../zjy5/chibtaici/README.md`](../zjy5/chibtaici/README.md)
- zjy7 / zjy8 / zjy6 / zjy12 / zjy10 / zjy2：各自目录下的 `README.md`

> 说明：测试报告与版本记录中的 `artifacts/...`、`logs/...` 等路径指向原开发工作区的原始产物，
> 这些原始日志/数据库/二进制**未随展示仓库分发**；报告中的结论、指标与证据索引保留供对照。
> 本仓库中的 `D:\xiangmudaima`、`/mnt/d/xiangmudaima`、`192.168.x.x`、`COM7` 等均为原开发环境示例。
