# 提示词画板 · 版本对照 / Editions

本页说明「提示词画板」两个**彼此独立**的仓库与 npm 包的区别，帮你一眼判断该装哪个。完整功能文档见 [README.md](README.md)。

| 维度 | 纯净版 `dsh-prompt-board-clean` | 老版 `dsh-prompt-board` |
|---|---|---|
| 定位 | **纯绿色 / 不适用 NSFW**（General-purpose / not for NSFW）：面向通用提示词、画质负向词、工作流编排与节点画布 | **老版含 NSFW**（Legacy edition, contains NSFW）：仅面向需要这类内容的老用户，保留不动 |
| GitHub 仓库 | [xiaocxiaohai666/dsh-prompt-board-clean](https://github.com/xiaocxiaohai666/dsh-prompt-board-clean) | [xiaocxiaohai666/dsh-prompt-board](https://github.com/xiaocxiaohai666/dsh-prompt-board) |
| npm 包名 | `dsh-prompt-board-clean` | `dsh-prompt-board` |
| NSFW 词表与解禁路线 | 不含成人/敏感词表、不含 NSFW 解禁 LoRA 与越狱路线（not for NSFW） | 含 NSFW 词表、解禁 LoRA 与对应路线 |
| 敏感性分级 / 门控 | 不含敏感性分级与模型门控（no sensitivity grading / model gating） | 含敏感性分级与模型门控 |
| 随包技能与文档 | 不含成人向随包技能与文档；只保留通用出图手册（见 `skills/`） | 含成人向随包技能与文档 |
| 词库与提示词 | 首次安装自带随包**通用词库**；身材比例只保留中性表述（腰线 / 腰臀比 / 身高骨架 / 体态） | 含 NSFW 词表与对应提示词内容 |
| 画布与通用功能 | 完整保留：词库、工作流、局部重绘 / 参考图、队列、全功能节点画布、子图、媒体预览等 | 同样保留这些通用能力 |
| 数据落点与是否共存 | 两版都是 DSH 插件，独立安装、独立数据落点；包名与插件 id 均为 `dsh-prompt-board-clean`，不与老版撞名，**可共存、互不覆盖** | 包名与插件 id 为 `dsh-prompt-board`，独立数据落点，**可与纯净版共存** |
| 该选哪个 | 想要通用提示词画板 + 完整画布、纯绿色公开仓库 → **装这一版** | 明确需要老版 NSFW 词表与路线 → **继续用老版** |

## 两版互不覆盖 / Independent installations

两版使用不同的 npm 包名与插件 id（`dsh-prompt-board-clean` vs `dsh-prompt-board`），各自有独立的数据落点，可以同时在同一个 DSH profile 里安装、各自启用或停用，互不覆盖词库、工作流索引与个人数据；HTTP 路由前缀 `/prompt-board/*` 与环境变量 `PROMPT_BOARD_*` 为兼容沿用，不影响两版隔离。老仓库保持原样，不再接收纯净化改造。

## 如何从老版迁移到纯净版 / Migrating

1. 在插件管理器里安装 `dsh-prompt-board-clean`（或从纯净版仓库 clone 后按本地目录安装，命令见 [README.md](README.md) 的「安装」一节），无需先卸载老版。
2. 按需停用老版 `dsh-prompt-board`：两版互不覆盖，停用或卸载老版不会删除纯净版的数据，也不会动老仓库。
3. 纯净版首次安装自带随包通用词库，打开「词库」分页即有词条。`data/workflows.json`、`data/poses.json`、`data/workflow-meta.json` 含本机路径或本机扫描结果，不随包发布，需按 [`data/README.md`](data/README.md) 跑对应 `node scripts/build-*.mjs` 本地生成——这是设计如此，不是装坏。
4. 若要从零重建自己的词库或工作流，按 [README.md](README.md) 的「私人特色化」与「数据文件」两节操作；老版的私有词库与工作流文件可按本机路径重新扫描导入，不涉及任何仓库改动。
5. 装完（或重载插件 / 重启 DSH 并刷新页面）后左侧栏出现「画布」入口即生效；排查见 [README.md](README.md) 的「故障排查」与 [`docs/CANVAS.md`](docs/CANVAS.md)。
