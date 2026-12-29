# Codex 插件与技能清单

这是 [YangZiyou（@supdeme）](https://github.com/supdeme) 当前这台 Mac 上，**Codex 实际可见、已安装并启用的插件与技能清单**。

- 快照日期：2026-12-29（Asia/Shanghai）
- 环境：macOS 27.2 / arm64 / Codex CLI `0.180.0-alpha.5.1`
- 插件管理器：**15 个已安装且启用**，全部由 Codex 自带 `codex plugin list` 核对
- 插件内嵌 Skills：**28 个 SKILL.md**（分布在 10 个插件中；另 5 个插件只提供工具能力）
- 独立全局 Skills：**2 个**，位于 `~/.agents/skills`
- Codex 自动系统 Skills：**7 个**，位于 `~/.codex/skills/.system`
- **本机可用 Skills 合计：37 个**
- 机器可读清单：[`INVENTORY.json`](INVENTORY.json)
- 给 AI 阅读的能力路由与学习速查表：[`AI_SKILLS.md`](AI_SKILLS.md)
- 按单个 Skill 的完整索引：[`docs/skills.md`](docs/skills.md)
- 延伸阅读：[Superpowers 详细介绍](docs/superpowers.md)

> 这里的“插件”指 Codex 插件管理器管理的插件；独立 Skills 和自动系统 Skills 单独列出，因此不会把同一个能力重复计数。仓库只记录名称、版本、来源和用途，不包含登录令牌、Cookie、API Key 或完整私人配置。

## Codex 管理的插件（15）

### OpenAI 官方运行时：办公与内容生产（5）

| 插件 | 版本 | 主要用途 |
|---|---|---|
| `documents` | `26.1221.11919` | 读取、创建、编辑、审阅 Word `.docx`；支持模板与样式、真实批注、修订痕迹、引用和逐页渲染检查 |
| `pdf` | `26.1221.11919` | 读取、创建、渲染、检查和验证 PDF；支持文字提取、版式检查及可填表 AcroForm 表单 |
| `spreadsheets` | `26.1221.11919` | 创建、清洗、计算、分析、可视化电子表格；覆盖 `.xlsx/.xls/.csv/.tsv` 及连接的 Google Sheets、Space Sheets、Excel 工作流；内含 `Spreadsheets`、`excel-live-control` |
| `presentations` | `26.1221.11919` | 创建、编辑、验证演示文稿；覆盖 Spaces、PowerPoint/PPTX、Google Slides，支持模板、图表、表格、演讲备注 |
| `template-creator` | `26.1221.11919` | 从文件、Google Docs/Slides/Sheets、图片、邮件、Slack 消息、Site 项目等创建和更新个人模板 |

前三个工作技能就是视频所说的 **Office Trio**：`documents + spreadsheets + presentations`。这台机器实际还加载了 `pdf` 和 `template-creator`。

### OpenAI 官方应用运行时与内置能力（6）

| 插件 | 版本 | 主要用途 |
|---|---|---|
| `codex-app-tools` | `26.1218.102019` | Codex 桌面应用的内部工具接口，通过 MCP 运行 |
| `browser` | `26.1218.102019` | 内置浏览器／Browser Use：打开、检查、导航、测试、点击、输入、截图本地网页、`localhost`、`file://` 和当前应用内浏览器标签页 |
| `unified-computer-use` | `26.1218.102019` | 应用管理的统一自动化运行时；当前会话通过 `mcp__cua_repl` 使用浏览器和计算机操作接口 |
| `computer-use` | `1.0.1002638` | 桌面计算机控制：查看屏幕、操作鼠标键盘与应用；适合 GUI 验证、应用设置和跨应用流程 |
| `plan` | `0.45.2` | 将 `/plan` 升级为 `@Plan`，在实现前形成结构化计划 |
| `visualize` | `1.1.1` | 对话内可视化：图表、地图、模拟、交互式仪表盘、3D 模型、UI 预览等 |

**Computer Use 在本次安装前就已存在并启用**，本次核对的是 `computer-use`、`unified-computer-use` 和实际运行时会话，没有重复安装。

### OpenAI 官方精选目录中额外启用的插件（4）

| 插件 | 安装版本 | 主要用途 |
|---|---|---|
| `superpowers` | `6.3.0` | 完整软件开发工作流：需求澄清、计划、Git worktree、子 Agent 执行、TDD、排错、审查、验证和分支收尾；内含 14 个 Skills |
| `hyperframes` | 插件包 `0.1.2`；CLI `0.10.81` | HeyGen 开源代码生成视频框架：HTML/CSS/JS、GSAP、字幕、配音、音频响应视觉、网站转视频、渲染 MP4 |
| `github` | 包 `0.1.12`，目录快照 `e9ae26d8` | GitHub 连接器 + CLI：检查仓库、分拣 PR/issue、排查 CI、发布修改 |
| `coderabbit` | 包 `1.1.4`，目录快照 `e9ae26d8` | CodeRabbit AI 代码审查；内含 `coderabbit-review` |

Superpowers 与 HyperFrames 是本次新装。Superpowers 的官方精选包为 `6.3.0`，上游 GitHub 当前已发布 `7.1.0`；HyperFrames 的插件包版本和实际运行的 npm CLI 版本分别记录，避免混淆。

## 独立全局 Skills（2）

两者都放在 `~/.agents/skills`，是 Codex 可直接读取的通用 Skills 目录，不占用上面的 15 个插件名额。

### 1. `caveman` — 只装 Skill，不装完整运行时

- 来源：[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)，提交 `95227c7c981aa64e97c2398cb3d704e2612fe4b7`
- 路径：`~/.agents/skills/caveman`
- 调用：在新 Codex 会话里使用 `$caveman`；说 `stop caveman` 或 `normal mode` 结束
- 功能：先给结论、删掉客套和铺垫，像极简电报；代码、命令、路径、数字、报错和技术事实保持原样，安全提醒仍用完整句
- 本次只安装了 `caveman` 这一个低风险 Skill。**没有安装**完整 CLI、本地代理、自动压缩、Auto、Blocks、hooks、遥测 MCP 或额外 21 个技能
- 安装时对仓库全部 22 个技能做批量选择的方案被打断：仓库中 `caveman-discover`、`caveman-setup`、`caveman-stats` 等辅助技能出现 Critical/High 审计告警。本次没有绕过审计，而是只选择审计为 Low 的 `caveman`

### 2. `playwright-cli` — 浏览器自动化 CLI + Skill

- 来源：[microsoft/playwright-cli](https://github.com/microsoft/playwright-cli)
- CLI：`@playwright/cli 0.1.27`，位于 `/opt/homebrew/bin/playwright-cli`
- Skill：`~/.agents/skills/playwright-cli`
- 浏览器：Google Chrome for Testing `160.0.8195.19`（Playwright Chromium v1259），位于 `~/Library/Caches/ms-playwright/chromium-1259`
- 全局默认配置：`~/.playwright/cli.config.json`，设置 `browser.browserName = chromium`
- 功能：打开／翻页、读取结构化页面快照、点击、输入、填表、上传下载、处理弹窗、标签页、Cookie／存储、网络检查、截图、导出 PDF、录制与跟踪
- 这是 **CLI + Skill** 路线，没有安装 Playwright MCP，也没有向 Codex 添加 MCP 服务器或代理路由
- 冒烟测试通过：实际打开 `https://example.com`，取得标题为 `Example Domain` 的结构化快照 `r1`，随后正常关闭浏览器

## Codex 自动系统 Skills（7）

这些是 Codex 随应用自动维护的系统技能，不通过插件市场逐个安装，也不计入上面的 15 个插件。

| 系统 Skill | 用途 |
|---|---|
| `create-statusline` | 创建和定制 Codex 状态栏 |
| `imagegen` | 图像生成与编辑 |
| `match-settings-to-the-task` | 按任务匹配合适的 Codex 设置 |
| `openai-docs` | 查询 OpenAI 官方文档和最新资料 |
| `review-agent` | 代码审查辅助 |
| `skill-creator` | 创建、组织和验证新 Skills |
| `skill-installer` | 查找、安装和管理 Skills |

## 本次安装与验证记录

| 视频序号 | 项目 | 本次实际动作 | 验证结果 |
|---:|---|---|---|
| 1 | Computer Use | 已有官方 `computer-use` / `unified-computer-use`，无需重装 | 插件状态为 `installed, enabled`；当前会话存在 `mcp__cua_repl` 计算机操作接口 |
| 2 | Caveman | 只用 Skills CLI 安装 `caveman` 单技能，复制到 `~/.agents/skills/caveman` | `skills ls -g` 识别；审计 `Gen Safe / Socket 0 alerts / Snyk Low`；无完整 CLI、代理或 hooks |
| 3 | Playwright | 安装 Node/npm、全局 `@playwright/cli`、Codex Skill、Chrome for Testing 与全局 Chromium 配置 | `playwright-cli --version` 为 `0.1.27`；实际打开网页、读取快照、关闭均成功 |
| 4 | Superpowers | `codex plugin add superpowers@openai-api-curated` | 插件状态为 `installed, enabled`；核对到 14 个 `SKILL.md` |
| 6 | HyperFrames | `codex plugin add hyperframes@openai-api-curated`，并用 Homebrew 安装 Node 与 FFmpeg | 插件状态为 `installed, enabled`；`npx hyperframes --version` 返回 `0.10.81`；Node `v26.15.1`、FFmpeg `9.1` 可用 |

本次由 Homebrew 安装的系统依赖：`node 26.15.1_3`、`ffmpeg 9.1_1`（含 Homebrew 管理的传递依赖）。Node 满足 Playwright 的 Node.js 20+ 和 HyperFrames 的 Node.js 22.19+ 要求；FFmpeg 供 HyperFrames 本地渲染使用。

## 复现命令

以下是在这台机器上实际使用的命令。不同 Codex 账号的市场显示名可能是 `openai-curated`，请先用 `codex plugin list` 核对本机名称。

```bash
# Codex 官方精选插件
codex plugin add superpowers@openai-api-curated
codex plugin add hyperframes@openai-api-curated

# Caveman：只安装单技能（不绕过仓库级审计，不装完整运行时）
npx -y skills add JuliusBrussee/caveman -a codex -g --skill caveman -y

# Playwright CLI + Codex Skill + 无头浏览器
npm install -g @playwright/cli@latest
playwright-cli install --skills=agents --global
playwright-cli install-browser chromium

# HyperFrames 本地运行依赖
brew install node ffmpeg
```

Playwright 在本机的全局配置为：

```json
{
  "browser": {
    "browserName": "chromium"
  }
}
```

## 与视频六项清单的对应关系

| 视频项目 | 当前状态 |
|---|---|
| Computer Use | 已有并启用；对应 `computer-use`、`unified-computer-use`，桌面操作可用 |
| Caveman | 已装 Skill 版；不启用代理／hooks，只有极简回答模式 |
| Playwright | 已装微软当前推荐的 CLI + Skill 路线，并验证浏览器可运行 |
| Superpowers | 已从 Codex 官方精选目录安装；非常适合插件开发、复杂功能和重视测试的项目 |
| Office Trio | 原有 `documents`、`spreadsheets`、`presentations`；另有 `pdf`、`template-creator` |
| HyperFrames | 已从 Codex 官方精选目录安装；Node、FFmpeg 与 CLI 已核验，可用于代码驱动的动效视频 |

## 维护方法

```bash
codex plugin list                 # 查看平台管理的全部插件与启停状态
npx -y skills ls -g --json        # 查看 ~/.agents/skills 下的独立全局技能与来源
codex plugin marketplace upgrade  # 刷新已配置的插件市场目录
```

更新插件后，请同步修改 `INVENTORY.json`、上面的版本与日期；如果是新增或移除插件，也更新计数和对应表格。
