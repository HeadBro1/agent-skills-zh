# agent-skills 入门指南

agent-skills 可与任何接受 Markdown 指令的 AI 编码代理配合使用。本指南介绍通用方法。如需特定工具的设置，请参阅专门的指南。

## 技能的工作原理

每个技能都是一个 Markdown 文件（`SKILL.md`），描述了特定的工程工作流。当加载到代理的上下文中时，代理会遵循该工作流——包括验证步骤、需要避免的反模式以及退出标准。

**技能不是参考文档。** 它们是代理遵循的逐步流程。

## 快速开始（任何代理）

### 1. 克隆仓库

```bash
git clone https://github.com/addyosmani/agent-skills.git
```

### 2. 选择技能

浏览 `skills/` 目录。每个子目录包含一个 `SKILL.md`，其中包含：
- **何时使用** — 表明该技能适用的触发条件
- **流程** — 逐步工作流
- **验证** — 如何确认工作已完成
- **常见合理化借口** — 代理可能用来跳过步骤的借口
- **红旗** — 表明技能被违反的迹象

### 3. 将技能加载到代理中

将相关的 `SKILL.md` 内容复制到代理的系统提示、规则文件或对话中。最常见的方法：

**系统提示：** 在会话开始时粘贴技能内容。

**规则文件：** 将技能内容添加到项目的规则文件（CLAUDE.md、.cursorrules 等）中。

**对话：** 在给出指令时引用技能："对此变更遵循 test-driven-development 流程。"

### 4. 使用元技能进行发现

首先加载 `using-agent-skills` 技能。它包含一个流程图，将任务类型映射到相应的技能。

## 推荐配置

### 最小配置（从这里开始）

将三个核心技能加载到规则文件中：

1. **spec-driven-development** — 用于定义要构建什么
2. **test-driven-development** — 用于证明代码有效
3. **code-review-and-quality** — 用于在合并前验证质量

这三个技能覆盖了 AI 辅助开发中最关键的质量缺口。

### 完整生命周期

要获得全面覆盖，按阶段加载技能：

```
启动项目:  spec-driven-development → planning-and-task-breakdown
开发期间:  incremental-implementation + test-driven-development
合并之前:  code-review-and-quality + security-and-hardening
部署之前:  shipping-and-launch
```

### 按需加载

不要一次加载所有技能——这会浪费上下文。加载与当前任务相关的技能：

- 做 UI 工作？加载 `frontend-ui-engineering`
- 调试？加载 `debugging-and-error-recovery`
- 设置 CI？加载 `ci-cd-and-automation`

## 技能结构

每个技能遵循相同的结构：

```
YAML 前置信息 (name, description)
├── 概述 — 此技能做什么
├── 何时使用 — 触发条件和适用场景
├── 核心流程 — 逐步工作流
├── 示例 — 代码示例和模式
├── 常见合理化借口 — 借口和反驳
├── 红旗 — 表明技能被违反的迹象
└── 验证 — 退出标准检查清单
```

完整规范请参阅 [skill-anatomy.md](skill-anatomy.md)。

## 使用代理

`agents/` 目录包含预配置的代理角色：

| 代理 | 用途 |
|-------|---------|
| `code-reviewer.md` | 五维度代码审查 |
| `test-engineer.md` | 测试策略和编写 |
| `security-auditor.md` | 漏洞检测 |

当需要专业审查时，加载代理定义。例如，要求你的编码代理"使用 code-reviewer 代理角色审查此变更"并提供代理定义。

## 使用命令

`.claude/commands/` 目录包含 Claude Code 的斜杠命令：

| 命令 | 调用的技能 |
|---------|---------------|
| `/spec` | spec-driven-development |
| `/plan` | planning-and-task-breakdown |
| `/build` | incremental-implementation + test-driven-development |
| `/test` | test-driven-development |
| `/review` | code-review-and-quality |
| `/ship` | shipping-and-launch |

## 使用参考资料

`references/` 目录包含补充检查清单：

| 参考资料 | 配合使用 |
|-----------|----------|
| `testing-patterns.md` | test-driven-development |
| `performance-checklist.md` | performance-optimization |
| `security-checklist.md` | security-and-hardening |
| `accessibility-checklist.md` | frontend-ui-engineering |

当需要技能未涵盖的详细模式时，加载参考资料。

## 规格和任务产物

`/spec` 和 `/plan` 命令会创建工作产物（`SPEC.md`、`tasks/plan.md`、`tasks/todo.md`）。在工作进行期间，将它们视为**活文档**：

- 在开发期间将它们保留在版本控制中，以便人类和代理拥有共同的真相来源。
- 当范围或决策发生变化时更新它们。
- 如果你的仓库不希望长期保留这些文件，在合并前删除它们或将文件夹添加到 `.gitignore`——工作流不要求它们永久存在。

## 提示

1. **对于任何非简单工作，从 spec-driven-development 开始**
2. **编写代码时始终加载 test-driven-development**
3. **不要跳过验证步骤**——它们是整个流程的核心
4. **有选择地加载技能**——更多上下文并不总是更好
5. **使用代理进行审查**——不同视角能发现不同问题
