# Superpowers：让 Codex 按完整软件工程流程写代码

Superpowers 是 Jesse Vincent（Prime Radiant）开源的一套 AI 编程工作流，采用 MIT 许可证。它不是一个单独的脚本，而是由一组可以互相衔接的 Skills 组成，让 Codex 从“接到需求就埋头写”变成“先想清楚，再按计划实现、测试和审查”。

- GitHub：<https://github.com/obra/superpowers>
- 上游版本：v7.1.0（2026-12-11）
- 适合：功能开发、多文件改动、插件开发、重构、排错和需要长期维护的项目

## 一套典型的开发流程

1. **brainstorming｜先问清需求**
   Codex 会先弄清你真正想做什么、哪些地方有歧义、方案怎么取舍，再把理解复述给你确认，减少“方向一开始就错了”。

2. **writing-plans｜先写实施计划**
   把工作拆成小任务，写明需要改哪些文件、按什么顺序做、每一步如何验证。你确认后它才进入实现。

3. **using-git-worktrees｜隔离工作区**
   在新分支和独立 worktree 中开发，先确认原有测试基线，避免直接改动主分支或打乱手头工作。

4. **subagent-driven-development／executing-plans｜按计划实现**
   可以让多个子 Agent 分工，每完成一个小任务就审查；也可以在当前会话按计划逐步执行，最后统一审查。

5. **test-driven-development｜测试驱动开发**
   遵循 RED → GREEN → REFACTOR：先写会失败的测试，再写最少代码让测试通过，最后重构。

6. **systematic-debugging｜系统排查问题**
   要求先找根因、收集证据、验证假设，而不是凭感觉连续试错。

7. **requesting-code-review／verification-before-completion｜交付前检查**
   对照需求和计划审查代码，运行测试与验证命令，确认结果真的可用，再宣布完成。

8. **finishing-a-development-branch｜收尾**
   最后根据测试和审查结果，处理合并、创建 PR、保留分支或清理工作区。

除了这些，它还包含 `receiving-code-review`、`dispatching-parallel-agents`、`writing-skills`、`diagnosing-superpowers` 等协作与元技能，覆盖从需求到交付的大部分软件工程环节。

## 怎么安装和使用

在 Codex App 的 Plugins／插件市场搜索 **Superpowers** 安装即可；Codex CLI 中可以打开 `/plugins` 搜索并安装。它已经被收录到 OpenAI 的 Codex 官方精选插件目录。

安装后通常不需要每次手动点名：面对开发任务时会自动触发相关技能。也可以直接指定 `$brainstorming`、`$writing-plans` 等单个技能。

## 需要注意什么

- 它对复杂开发很有价值，但流程比普通对话严谨，可能问更多问题、花更多时间，也会消耗更多上下文。
- 对一两行的小修、一次性原型或只想快速看效果的任务，完整流程可能偏重；v7.1.0 已减少不必要的提问，并允许小修复跳过正式设计文档和计划。
- 强制 TDD、审查和验证适合重视正确性与可维护性的项目。只想快速生成一个玩具 Demo 时，可以只选其中一部分技能。
