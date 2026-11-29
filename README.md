# 项目名称

| 项目概况 | 内容 |
| --- | --- |
| 要解决的问题 | 待填写 |
| 本次范围与预计交付物 | 待填写 |
| 完成标准 | 待填写，可链接需求或验收约定 |
| 负责人和协作者 | 待填写 |
| 当前状态与下一步 | 待填写 |
| 最近更新 | YYYY-MM-DD |

## 日常入口

| 入口 | 地址或相对路径 | 维护人 |
| --- | --- | --- |
| 任务执行记录 | [打开任务目录](task/README.md) | 各任务负责人 |
| 已确认的变更 | [变更记录](CHANGELOG.md) | 变更负责人 |
| 团队任务看板（如有） | 待填写 | 待填写 |
| 代码、固件或设计工程 | 待填写 | 待填写 |
| 项目资料平台 | 待填写 | 待填写 |
| 测试、制品或发布平台 | 待填写 | 待填写 |

需要跨会话继续做的任务，在 `task/` 下建立独立目录。AI 协作约定见 [AGENTS.md](AGENTS.md)。

## 目录说明

`docs/` 存放项目日常维护的资料。新资料按下面的用途归位，已有正式版本可以直接引用其位置或链接。

| 目录 | 放什么 | 从哪里开始 |
| --- | --- | --- |
| `src/` | 应用、库或固件源码，按所用框架组织 | 有框架专用目录时沿用其布局 |
| `tests/` | 单元、集成等可运行的测试及相关样例 | 正式测试报告放在 `docs/verification/reports/` |
| `task/` | 每个任务一个目录，`todo.md` 记录目标、进展、实际验证、阻塞和下一步 | [任务使用说明](task/README.md) |
| `task/_template/` | 新建任务时复制的起步文件 | [todo.md 模板](task/_template/todo.md) |
| `docs/project/` | 项目计划、里程碑、风险和范围变更 | [计划与风险](docs/project/plan-and-risks.md) |
| `docs/project/meetings/` | 会议纪要、评审结论和行动项 | 可以按日期命名，例如 `YYYY-MM-DD-design-review.md` |
| `docs/requirements/` | 正式需求、范围和可验证的验收标准 | [需求与验收标准](docs/requirements/requirements-and-acceptance.md) |
| `docs/requirements/references/` | 可共享的规格书、标准、器件手册和调研参考 | 在需求文档中登记来源和版本 |
| `docs/design/` | 系统设计、模块职责、接口说明和工程入口 | [系统设计与工程入口](docs/design/system-design.md) |
| `docs/design/decisions/` | 已确认的技术选择、原因和影响 | [技术决策记录](docs/design/decisions/decision-record.md) |
| `docs/verification/` | 验证安排、验收范围和正式结论 | [验证与验收记录](docs/verification/verification-and-acceptance.md) |
| `docs/verification/reports/` | 每轮测试报告、复验结果与证据链接 | 可按版本、板卡或测试批次命名 |
| `docs/releases/` | 正式发布的版本组合、制品入口和移交记录 | [发布清单](docs/releases/release-manifest.md) · [移交与结项](docs/releases/handover-and-closeout.md) |
| `docs/operations/` | 部署操作、日常维护、排障、备份与恢复 | [运行手册](docs/operations/runbook.md) |

例如，固件修改在 `task/<任务>/todo.md` 记「编译通过，待上板」。上板后，把正式测试报告放进 `docs/verification/reports/`，再从任务记录链接过去。

## 变更记录

已确认、待发布的改动放进 [CHANGELOG.md](CHANGELOG.md) 顶部的 `Unreleased`。正式发布时，将本次发布纳入的条目归到实际版本和日期，并在发布清单中链接对应版本。基于模板启动新项目时，从空的 `Unreleased` 开始。

## 工程接入

模板提供 `src/` 和 `tests/` 作为默认起点。采用框架脚手架时，源码、测试和构建配置跟随工具链约定。例如 ESP-IDF 通常使用 `main/`、`components/`，PlatformIO 的测试目录通常是 `test/`。多个工程共用一个仓库时，可以按实际模块建立 `apps/web/`、`apps/api/`、`firmware/` 或 `hardware/`。在项目首页登记对应入口和构建目录。

| 需要存放 | 可选目录 |
| --- | --- |
| 可重复运行的辅助脚本 | `scripts/` 或项目已有的 `tools/` |
| 部署配置和脚本 | `deploy/` 或项目已有的基础设施仓库 |
| 草稿、导出、截图和预览 | `output/`，正式验收与交付在 `docs/` 登记 |
| 可共享的测试样例 | `tests/fixtures/` 或工具链约定路径 |

根 `.gitignore` 已覆盖常见本地杂项和 `.env` 文件，保留环境样例。接入工程时合并工具链的忽略规则。按项目实际用途判断是否忽略 `output/` 或其他产物目录。
