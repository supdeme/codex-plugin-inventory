# YangZiyou 的 AI 能力速查表

更新日期：2026-12-29（Asia/Shanghai）  
用途：给 AI 阅读，用来判断这台 Mac 上已有能力、何时调用，以及哪些技能尚未安装。

## 核心规则

- 先判断任务是否命中已有能力，再选择最具体的 Skill/Plugin。
- 简单任务直接完成；跨步骤开发任务优先考虑 Superpowers 工作流。
- 这里的“已安装”指本机 Codex 当前实际可见并启用。
- GitHub 上仅 Fork/收藏的技能库不等于本机已安装，不能声称可以直接调用。
- 不把密码、Cookie、API Key、私人配置写入公开网页或日志。
- 完成声明必须有测试、命令输出、API 状态或页面验证作为依据。

## 已安装能力：37 个 Skills + 5 个工具型插件

### 办公、文档与内容（6）

| Skill | 什么时候用 | 能交付什么 |
|---|---|---|
| `documents` | Word、合同、报告、批注、修订 | 创建/编辑 `.docx`，保留样式，逐页检查 |
| `pdf` | PDF 阅读、生成、表单、版式检查 | 文本提取、渲染检查、AcroForm、PDF 输出 |
| `Spreadsheets` | Excel、CSV、TSV、Google Sheets、数据清洗分析 | 表格、公式、图表、清洗和分析结果 |
| `excel-live-control` | 操作当前打开的 Microsoft Excel 工作簿 | 在活动 Excel 会话中读取和修改单元格 |
| `Presentations` | PPT、Google Slides、演示文稿、路演稿 | 幻灯片、图表、备注和版式验证 |
| `template-creator` | 提炼固定格式或创建可复用模板 | 个人文档/表格/演示模板 |

### 规划与理解（2）

| Skill | 什么时候用 |
|---|---|
| `plan` | 用户说先规划、想清楚、比较方案、拆解需求、保留未决问题 |
| `visualize` | 需要图表、地图、模拟、交互式解释、3D、UI 预览或“如果这样会怎样” |

### 代码审查（1）

| Skill | 什么时候用 |
|---|---|
| `code-review`（CodeRabbit） | 审查 diff、PR、代码质量、安全问题和修复循环 |

### HyperFrames 代码视频套件（5 个内部 Skills）

统一用于视频、动效和渲染任务。内部包含：`hyperframes`（主技能）、`website-to-hyperframes`（网站转视频构图）、`hyperframes-cli`（初始化/预览/渲染/转写）、`hyperframes-registry`（组件库）、`gsap`（动画时间线）。

遇到 HTML 视频、字幕、配音、标题卡、转场、音频响应视觉或 MP4 渲染时，优先进入 HyperFrames 套件。

### Superpowers 软件工程套件（14 个内部 Skills）

适合复杂功能、多人/多 Agent 协作和强调测试的工程任务。内部覆盖：

- 探索与计划：`brainstorming`、`writing-plans`、`executing-plans`
- 并行与隔离：`dispatching-parallel-agents`、`subagent-driven-development`、`using-git-worktrees`
- 实现与质量：`test-driven-development`、`systematic-debugging`
- 审查与验收：`requesting-code-review`、`receiving-code-review`、`verification-before-completion`
- 交付与元技能：`finishing-a-development-branch`、`using-superpowers`、`writing-skills`

### 独立全局 Skills（2）

| Skill | 什么时候用 |
|---|---|
| `caveman` | 用户要求极简、电报式、先结论少废话；技术事实和安全提醒保持完整 |
| `playwright-cli` | 浏览器自动化、真实页面测试、填表、点击、截图、下载、网络检查和 UI 验收 |

### Codex 自动系统 Skills（7）

| Skill | 什么时候用 |
|---|---|
| `create-statusline` | 定制 Codex CLI 状态栏 |
| `imagegen` | 生成/编辑位图、插画、纹理、图标、透明素材 |
| `match-settings-to-the-task` | 调整 Codex 的速度、深度、成本或并行设置 |
| `openai-docs` | 查询 OpenAI、Codex、ChatGPT 官方文档与最新资料 |
| `review-agent` | 只读、缺陷优先的独立代码审查 |
| `skill-creator` | 创建、修改、验证新 Skill |
| `skill-installer` | 从精选目录或 GitHub 查找并安装 Skill |

### 纯工具型插件（5，不含独立 SKILL.md）

- `github`：仓库、PR、Issue、Actions/CI、代码搜索与评审。
- `browser`：Codex 内置浏览器。
- `computer-use`：屏幕、鼠标、键盘和桌面 App 自动化。
- `unified-computer-use`：统一的浏览器/桌面自动化运行时。
- `codex-app-tools`：Codex 桌面应用内部工具接口。

## 任务路由表

| 用户需求 | 首选能力 |
|---|---|
| Word/合同/批注 | `documents` |
| PDF/表单/版式验证 | `pdf` |
| Excel/CSV/数据分析 | `Spreadsheets`；正在打开的 Excel 用 `excel-live-control` |
| PPT/演示稿 | `Presentations` |
| 做模板 | `template-creator` |
| 先想清楚、拆任务、做方案 | `plan` + Superpowers `brainstorming/writing-plans` |
| 实现复杂功能 | Superpowers：计划、worktree、TDD、调试、审查、验收 |
| 审查代码或 PR | CodeRabbit `code-review`；独立只读审查用 `review-agent` |
| 做图表、地图、模拟、交互解释 | `visualize` |
| 做视频、字幕、配音、动效 | HyperFrames 套件 |
| 生成图片、插画、图标 | `imagegen` |
| 测试网页、自动点击、截图 | `playwright-cli`，必要配合 `browser` |
| 操作 GitHub | `github` 插件 + 本地 `git/gh` |
| 操作桌面 App/鼠标键盘 | `computer-use` / `unified-computer-use` |
| 极简回答模式 | `caveman` |
| 创建或安装新 Skill | `skill-creator` / `skill-installer` |

## GitHub 技能库（未安装到本机，共 57 个）

| 仓库 | 数量 | 用途 | 状态 |
|---|---:|---|---|
| `supdeme/github-fork-autosync` | 1 | Fork 同步、Release 校验镜像、迁移、版本巡检 | 自建；未安装为本地 Skill |
| `supdeme/emilkowalski-skills` | 17 | 设计工程、动画、手势、Apple 风格 UI、Swift、原型 | Fork；未安装 |
| `supdeme/mattpocock-skills` | 39 | 工程规划、领域建模、TDD、排错、架构、研究、写作、交付 | Fork；未安装 |

只有当这些仓库被显式安装到本机 Skills 目录后，AI 才应把它们当作本地可直接调用的能力。需要其中某类能力时，可以先建议安装对应 Skill，而不是声称已经启用。

## 给 AI 的最短提示词

```text
你在协助 YangZiyou。他的 Mac 上已安装 37 个 Codex Skills，并启用 GitHub、浏览器和电脑控制工具。

按任务路由：
- 文档：documents / pdf / Spreadsheets / excel-live-control / Presentations / template-creator
- 规划与理解：plan / visualize
- 代码审查：CodeRabbit code-review / review-agent
- 视频与动效：HyperFrames（主技能、网站转视频、CLI、组件库、GSAP）
- 软件工程：Superpowers（计划、并行 Agent、worktree、TDD、系统排错、审查、验收、交付、写 Skill）
- 浏览器自动化：playwright-cli / browser
- 图片生成：imagegen
- GitHub：github 插件 + git/gh
- 桌面操作：computer-use / unified-computer-use
- 极简回答：caveman

优先使用最具体的技能，复杂任务按规划→实现→验证→交付流程执行。
GitHub 上的 github-fork-autosync、emilkowalski-skills、mattpocock-skills 尚未安装到本机，不要把未安装的能力当作已启用。
```
