# Skills 完整索引

快照时间：2026-12-29（Asia/Shanghai）。本清单以这台 Mac 上实际存在且已启用的 `SKILL.md` 为准：

- 插件内嵌 Skills：28
- 独立全局 Skills：2
- Codex 自动系统 Skills：7
- **本机合计：37**

此外有 5 个已启用的能力插件不包含独立 `SKILL.md`：`codex-app-tools`、`browser`、`unified-computer-use`、`computer-use`、`github`。它们是工具运行时或连接器，不与上述 37 个 Skills 重复计数。

## 一、办公与内容生产（6）

| Skill | 用途 | 来源 |
|---|---|---|
| `documents` | 读取、创建、编辑、批注和审阅 Word `.docx`，交付前逐页渲染检查 | `documents` 插件 |
| `pdf` | 读取、创建、渲染和验证 PDF，包括文字提取、版式检查和可填表 AcroForm | `pdf` 插件 |
| `Spreadsheets` | 创建、清洗、分析和可视化 `.xlsx/.xls/.csv/.tsv`、Google Sheets 与 Space Sheets | `spreadsheets` 插件 |
| `excel-live-control` | 控制当前打开的 Microsoft Excel 工作簿并连续修改活动会话 | `spreadsheets` 插件 |
| `Presentations` | 创建和编辑 Spaces、PowerPoint、Google Slides 演示文稿并验证版式 | `presentations` 插件 |
| `template-creator` | 从文档、图片、邮件、Slack 或 Site 项目提炼并更新可复用的个人模板 | `template-creator` 插件 |

## 二、规划与可视化（2）

| Skill | 用途 | 来源 |
|---|---|---|
| `plan` | 在动手前澄清目标、讨论取舍并形成简短计划与未决问题 | `plan` 插件 |
| `visualize` | 在对话内生成图表、地图、模拟、交互工具、3D 模型和 UI 预览 | `visualize` 插件 |

## 三、代码审查（1）

| Skill | 用途 | 来源 |
|---|---|---|
| `code-review`（CodeRabbit） | 调用 CodeRabbit AI 审查代码差异、PR 反馈和质量问题，并协助修复 | `coderabbit` 插件 |

## 四、HyperFrames 代码视频（5）

| Skill | 用途 | 来源 |
|---|---|---|
| `hyperframes` | 用 HTML/CSS/JS 创建视频构图、字幕、配音、标题卡、转场和音频响应视觉 | `hyperframes` 插件 |
| `website-to-hyperframes` | 把网站内容转换为 HyperFrames 视频构图 | `hyperframes` 插件 |
| `hyperframes-cli` | 初始化、检查、预览、渲染、转写和诊断 HyperFrames 项目 | `hyperframes` 插件 |
| `hyperframes-registry` | 安装并接入 HyperFrames Registry 的预制块、组件和 `hyperframes.json` | `hyperframes` 插件 |
| `gsap` | 编写 GSAP 时间线、缓动、交错动画与性能优化代码 | `hyperframes` 插件 |

## 五、Superpowers 软件工程工作流（14）

| Skill | 用途 |
|---|---|
| `using-superpowers` | 入口规则：开始任务前先判断并调用合适的 Skills |
| `brainstorming` | 在实现功能、组件或行为改动前澄清意图、需求和设计 |
| `writing-plans` | 把规格和多步骤需求转成可执行的实现计划 |
| `executing-plans` | 按书面计划分阶段执行，并在检查点审查 |
| `using-git-worktrees` | 为隔离的功能开发创建独立 Git worktree 工作区 |
| `subagent-driven-development` | 把独立任务分派给多个子 Agent，并在当前会话协调实现 |
| `test-driven-development` | 在写功能或修复代码前先写失败测试，执行红绿重构循环 |
| `systematic-debugging` | 面对缺陷、测试失败或异常行为时先系统定位根因再修复 |
| `requesting-code-review` | 完成重要功能或合并前请求独立代码审查 |
| `receiving-code-review` | 核实并技术性处理审查意见，避免盲从或表演式认同 |
| `verification-before-completion` | 宣称完成或通过前先运行验证命令并核对证据 |
| `finishing-a-development-branch` | 功能完成且测试通过后，决定合并、提交 PR 或清理分支 |
| `dispatching-parallel-agents` | 把两个以上互不依赖的任务并行交给多个 Agent |
| `writing-skills` | 创建、修改和验证 Codex Skills |

## 六、独立全局 Skills（2）

| Skill | 用途 | 来源 |
|---|---|---|
| `caveman` | 进入极简电报式回答模式，先给结论、删去铺垫，同时保留技术事实与安全提醒 | `~/.agents/skills/caveman` |
| `playwright-cli` | 用 Playwright CLI 控制浏览器、读取页面快照、填表、下载、截图、PDF 和网络检查 | `~/.agents/skills/playwright-cli` |

## 七、Codex 自动系统 Skills（7）

| Skill | 用途 |
|---|---|
| `create-statusline` | 创建并启用自定义 Codex CLI 状态栏 |
| `imagegen` | 生成或编辑照片、插画、纹理、图标和透明背景位图 |
| `match-settings-to-the-task` | 按任务的深度、速度、成本或并行需求调整 Codex 设置 |
| `openai-docs` | 查询 OpenAI、Codex 和 ChatGPT 官方文档与最新资料 |
| `review-agent` | 对提交、分支差异或未提交改动做只读、缺陷优先的代码审查 |
| `skill-creator` | 创建或更新结构合理的 Codex Skill 及其辅助资源 |
| `skill-installer` | 从精选列表或 GitHub 仓库查找并安装 Skills 到 `$CODEX_HOME/skills` |

## 八、GitHub 上的技能库（未安装到本机）

| 仓库 | Skills 数 | 定位 |
|---|---:|---|
| [github-fork-autosync](https://github.com/supdeme/github-fork-autosync) | 1 | 自建：Fork 自动同步、Release 镜像、迁移和巡检 Skill |
| [emilkowalski-skills](https://github.com/supdeme/emilkowalski-skills) | 17 | Fork：设计工程、动画、手势、Apple 风格 UI、Swift 与原型技能 |
| [mattpocock-skills](https://github.com/supdeme/mattpocock-skills) | 39 | Fork：工程规划、领域建模、TDD、排错、架构、写作与交付技能 |

这三个仓库合计提供 **57 个当时可用的 Skill 文件**，当前位于 GitHub，不计入本机已安装的 37 个 Skills。
