# Agent 角色

专业角色，扮演单一角色、持有单一视角。每个角色是一个 Markdown 文件，由你的运行框架（Claude Code、Cursor、Copilot 等）作为系统提示词消费。

| 角色 | 定位 | 最适合 |
|---------|------|----------|
| [code-reviewer](code-reviewer.md) | 资深工程师 | 合并前的五维度审查 |
| [security-auditor](security-auditor.md) | 安全工程师 | 漏洞检测、OWASP 风格审计 |
| [test-engineer](test-engineer.md) | QA 工程师 | 测试策略、覆盖率分析、Prove-It 模式 |

## 角色与技能和命令的关系

三个层次，各司其职：

| 层次 | 是什么 | 示例 | 组合角色 |
|-------|-----------|---------|------------------|
| **技能（Skill）** | 带有步骤和退出标准的工作流 | `code-review-and-quality` | *怎么做* — 从角色或命令内部调用 |
| **角色（Persona）** | 带有视角和输出格式的角色 | `code-reviewer` | *谁来做* — 采用特定视角，产出报告 |
| **命令（Command）** | 面向用户的入口 | `/review`、`/ship` | *何时做* — 组合角色和技能 |

用户（或斜杠命令）是编排者。**角色不调用其他角色。** 技能是角色工作流中的必经环节。

## 何时使用各角色

### 直接调用角色
当你需要对当前变更获取单一视角且用户在交互循环中时，选择此方式。

- "审查这个 PR" → 直接调用 `code-reviewer`
- "`auth.ts` 中有安全问题吗？" → 直接调用 `security-auditor`
- "结账流程缺少哪些测试？" → 直接调用 `test-engineer`

### 斜杠命令（背后为单一角色）
当你有一个可重复的工作流，否则每次都需要重新解释时，选择此方式。

- `/review` → 将 `code-reviewer` 与项目的审查技能封装在一起
- `/test` → 将 `test-engineer` 与 TDD 技能封装在一起

### 斜杠命令（编排者 — 扇出）
仅当**独立的**调查可以并行运行并产出报告，然后由单个 agent 合并时，才选择此方式。

- `/ship` → 扇出到 `code-reviewer` + `security-auditor` + `test-engineer` 并行运行，然后将它们的报告综合为通过/不通过决策

这是本仓库唯一认可的编排模式。完整模式目录和反模式请参见 [references/orchestration-patterns.md](../references/orchestration-patterns.md)。

## 决策矩阵

```
工作是否是对单一产物的单一视角？
├── 是 → 直接调用角色
└── 否 → 子任务是否独立（无共享可变状态，无顺序依赖）？
         ├── 是 → 带并行扇出的斜杠命令（如 /ship）
         └── 否 → 由用户依次运行的顺序斜杠命令（/spec → /plan → /build → /test → /review）
```

## 实战示例：有效的编排

`/ship` 是本仓库中典型的扇出编排器：

```
/ship
  ├── (并行) code-reviewer    → 审查报告
  ├── (并行) security-auditor → 审计报告
  └── (并行) test-engineer    → 覆盖率报告
                  ↓
        合并阶段（主 agent）
                  ↓
        通过/不通过决策 + 回滚方案
```

为什么可行：
- 每个子 agent 操作相同的 diff，但产出**不同的视角**
- 它们之间没有依赖关系 → 真正的并行，实际的墙钟时间节省
- 每个在全新的上下文窗口中运行 → 主会话保持整洁
- 合并步骤很小且受益于完整上下文，因此留在主 agent 中

## 实战示例：无效的编排（不要这样构建）

一个 `meta-orchestrator` 角色，其职责是"决定调用哪个其他角色"：

```
/work-on-pr → meta-orchestrator
                  ↓ (判断"这需要审查")
              code-reviewer
                  ↓ (返回)
              meta-orchestrator (转述结果)
                  ↓
              用户
```

为什么失败：
- 纯路由层，没有领域价值
- 增加了两次转述环节 → 信息丢失 + 2× token 成本
- 用户已经知道他们想要审查；让他们直接调用 `/review`
- 重复了斜杠命令和 `AGENTS.md` 意图映射已经完成的工作

## 角色规则

1. 一个角色是一个单一角色，带有单一输出格式。如果你发现自己在添加第二个角色，请创建第二个角色文件。
2. **角色不调用其他角色。** 组合是斜杠命令或用户的职责。在 Claude Code 上这也是硬性平台约束——*"子 agent 不能生成其他子 agent"*——因此该规则由平台强制执行。
3. 角色可以调用技能（*怎么做*）。
4. 每个角色文件以"组合"块结尾，说明其适用位置。

## Claude Code 互操作

本仓库中的角色设计为无需修改即可作为 Claude Code 子 agent 和 Agent Teams 队友使用：

- **作为子 agent：** 启用此插件时自动发现（无需路径配置）。使用 Agent 工具并设置 `subagent_type: code-reviewer`（或 `security-auditor`、`test-engineer`）。`/ship` 是典型示例。
- **作为 Agent Teams 队友**（实验性，需要 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`）：在生成队友时引用相同的角色名称。角色的正文会**追加到**队友的系统提示词中作为额外指令（而非替换），因此你的角色文本叠加在负责人安装的团队协调指令（SendMessage、task-list 工具等）之上。

子 agent 只向主 agent 报告结果。Agent Teams 允许队友之间直接通信。当报告足够时使用子 agent；当子 agent 需要相互质疑发现时使用 Agent Teams（例如竞争假设调试）。完整映射请参见 [references/orchestration-patterns.md](../references/orchestration-patterns.md)。

插件 agent 不支持 `hooks`、`mcpServers` 或 `permissionMode` frontmatter——这些字段会被静默忽略。在此编写新角色时，避免依赖这些字段。

## 添加新角色

1. 创建 `agents/<role>.md`，使用与现有角色相同的 frontmatter 格式。
2. 定义角色、范围、输出格式和规则。
3. 在底部添加**组合**块（直接调用时机 / 通过什么调用 / 不要从其他角色调用）。
4. 将角色添加到本文件顶部的表格中。
5. 如果该角色启用了新的编排模式，请在 `references/orchestration-patterns.md` 中记录，而不是在角色文件本身中发明模式。
