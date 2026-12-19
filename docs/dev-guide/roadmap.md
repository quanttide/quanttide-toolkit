# quanttide-toolkit ROADMAP

## 预留项（2026-08-10 标注，暂不开发）

| # | 项 | 层 | 说明 |
|---|----|----|------|
| 1 | `quanttide-feishu-toolkit` | 基础设施层 | 统一底层依赖（预留） |
| 2 | 各领域库 base 依赖清理 | 领域层 | 后续遇到 base 残留逐渐拆解处理 |

## 演进记录

- 2026-12-16：`quanttide-index-toolkit` 改组为 `quanttide-core-toolkit`（包名 `quanttide-core`）：入口层撤掉——索引不是库，找库入口是本仓包清单；core 只留各应用共用的机制（本地目录、标准字段），补齐 Go / TypeScript / Dart / Rust / React 五个语言包。

- 2026-12-18：在 `adapters/` 下挂载 `quanttide-terraform-toolkit`（Terraform 适配标准库）。

- 2026-09-29：新增 `adapters/` 分区，挂载 `quanttide-pi-toolkit`（Pi 智能体接入）。分区由两个（domains、defaults）扩为三个。

- 2026-08-10：创建 `quanttide-founder-toolkit` 与 `quanttide-tech-toolkit`（应用层），挂载入元仓库；`quanttide-knowl-toolkit` 迁至 quanttide 组织。
- 2026-08-09：quanttide-base-toolkit 拆解完成。storage/fields → meta-toolkit（元领域）；base 历史 → index-toolkit（入口库）；本仓库成为元仓库（挂载 10 个领域 toolkit）。分层模型见 [README](../../README.md)。
