# Skills

## golang-code-simplifier

[golang-code-simplifier](golang-code-simplifier/SKILL.md) 是本仓库维护的通用 Go 清理与优化 Skill。

### 使用

将 `golang-code-simplifier/` 完整目录复制到目标项目的 `.agents/skills/`，或共用的 `~/.agents/skills/`。

```text
用 golang-code-simplifier 简化 games/br001，保持现有行为。
```

默认处理未提交的改动；指定目录时处理其中全部手写代码，包括 `_test.go`。改动留在工作区供审阅，不提交。

### 文件职责

只有一个 [SKILL.md](golang-code-simplifier/SKILL.md)，以官方 code-simplifier 为骨架：

- 5 条原则：保留行为、遵循 Go 规范、提升清晰度、保持平衡、聚焦范围
- 清理检查：覆盖字段、参数、局部变量等命名，以及控制流、职责和冗余，核对 Go 等价性前提
- 6 步流程：定范围与基线、通读并列清单、按函数批次修改、验证等价、分别验收行为等价性与清理充分性、按实际结果汇报
- 按需使用 `rg`、ast-grep、gopls 和项目已有格式/lint 工具；整包清理由独立 agent 只读复核，修正后只复核影响处

### 设计来源

借鉴 [Claude Code 官方 code-simplifier](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md) 的行为保持、清晰优先、尊重项目约定和聚焦改动的思路。未直接采用其中的 JavaScript/React 专用要求；Go 风格由目标项目和社区惯例决定，skill 只补充必要的等价性检查。

## 本机已安装的 GitHub Skills

本机用户目录中有 41 个来自 GitHub 的独立 Skills，按上游作者或维护团队分组。

| GitHub 来源 | 作者或维护团队 | 已安装的 Skills |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Matt Pocock（22） | `ask-matt`、`code-review`、`codebase-design`、`diagnosing-bugs`、`domain-modeling`、`grill-me`、`grill-with-docs`、`grilling`、`handoff`、`implement`、`implement-spec`、`improve-codebase-architecture`、`pr`、`research`、`retro`、`setup-matt-pocock-skills`、`tdd`、`to-spec`、`to-tickets`、`triage`、`wayfinder`、`writing-for-agents` |
| [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang) | samber（7） | `golang-benchmark`、`golang-concurrency`、`golang-context`、`golang-gopls`、`golang-lint`、`golang-performance`、`golang-refactoring` |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Dietrich Gebert（3） | `ponytail`、`ponytail-audit`、`ponytail-review` |
| [ast-grep/agent-skill](https://github.com/ast-grep/agent-skill) | ast-grep（2） | `ast-grep`、`ast-grep-outline` |
| [larksuite/cli](https://github.com/larksuite/cli) | Lark（2） | `lark-doc`、`lark-shared` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Addy Osmani（1） | `code-simplification` |
| [Claude Code 官方插件](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier) | Anthropic（1） | `code-simplifier`（Skill 适配版） |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Julius Brussee（1） | `caveman` |
| [lwx-cloud/kratos-skills](https://github.com/lwx-cloud/kratos-skills) | lwx-cloud（1） | `kratos-skills`（本仓库的 v3 改版，由软链接加载） |
| [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills/tree/main/skills/database-optimizer) | sickn33（1） | `database-optimizer`（来自其维护的合集） |

`code-simplifier`、`research`、`setup-matt-pocock-skills` 和 `wayfinder` 安装在 `~/.agents/skills/`，其余 37 个安装在 `~/.codex/skills/`。
