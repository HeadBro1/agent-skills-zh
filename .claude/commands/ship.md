---
description: 通过并行扇出到专家角色运行发布前检查清单，然后综合做出 GO/NO-GO 决策
---

调用 agent-skills:shipping-and-launch 技能。

`/ship` 是一个**扇出编排器**。它并行运行三个专家角色对当前更改进行审查，然后将他们的报告合并为一个包含回滚计划的 GO/NO-GO 决策。这些角色独立运行 — 无共享状态、无执行顺序 — 这正是并行执行在此场景下安全且有效的原因。

## 阶段 A — 并行扇出

使用 Agent 工具并发启动三个子代理。**在同一个助手轮次中发出所有三个 Agent 工具调用，使其并行执行** — 顺序调用违背了此命令的设计初衷。

在 Claude Code 中，每次调用传递与角色 `name` 字段匹配的 `subagent_type`：

1. **`code-reviewer`** — 对暂存更改或最近提交进行五轴审查（正确性、可读性、架构、安全性、性能）。输出标准审查模板。
2. **`security-auditor`** — 运行漏洞和威胁模型分析。检查 OWASP Top 10、密钥处理、认证/授权、依赖 CVE。输出标准审计报告。
3. **`test-engineer`** — 分析更改的测试覆盖。识别正常路径、边界情况、错误路径和并发场景中的缺口。输出标准覆盖分析。

在没有 Agent 工具的其他框架中，依次调用每个角色的系统提示，并将其输出视为并行返回 — 合并阶段仍然有效。

约束（来自 Claude Code 的子代理模型）：
- 子代理不能生成其他子代理 — 不要让一个角色委托给另一个角色。
- 每个子代理有自己的上下文窗口，仅将其报告返回给主会话。
- 如果你需要能互相交流而非仅汇报的团队成员，请使用 Claude Code Agent Teams 并将这些角色引用为队友类型（参见 `references/orchestration-patterns.md`）。

**角色解析。** 如果你在 `.claude/agents/` 或 `~/.claude/agents/` 中定义了自己的 `code-reviewer`、`security-auditor` 或 `test-engineer`，它们优先于此插件的版本 — `/ship` 会自动采用你的自定义配置。这是有意为之：插件子代理位于 Claude Code 作用域优先级表的底部，用户级定义按设计获胜。

## 阶段 B — 在主上下文中合并

三个报告全部返回后，主代理（而非子角色）进行综合：

1. **代码质量** — 汇总 `code-reviewer` 的 Critical/Important 发现以及任何失败的测试、lint 或构建输出。解决审查者之间的重复项。
2. **安全性** — 将 `security-auditor` 的任何 Critical/High 发现提升为发布阻断项。与 `code-reviewer` 的安全维度交叉参照。
3. **性能** — 从 `code-reviewer` 的性能维度提取；如适用，交叉检查 Core Web Vitals。
4. **可访问性** — 验证键盘导航、屏幕阅读器支持、对比度（三个角色未覆盖 — 在此直接处理，或调用可访问性检查清单）。
5. **基础设施** — 环境变量、迁移、监控、功能开关。直接验证。
6. **文档** — README、ADR、变更日志。直接验证。

## 阶段 C — 决策与回滚

生成单一输出：

```markdown
## Ship Decision: GO | NO-GO

### Blockers (发布前必须修复)
- [来源角色: Critical 发现 + file:line]

### Recommended fixes (发布前应修复)
- [来源角色: Important 发现 + file:line]

### Acknowledged risks (已知风险，仍决定发布)
- [风险 + 缓解措施]

### Rollback plan
- Trigger conditions: [触发回滚的信号]
- Rollback procedure: [具体步骤]
- Recovery time objective: [目标]

### Specialist reports (完整)
- [code-reviewer 报告]
- [security-auditor 报告]
- [test-engineer 报告]
```

## 规则

1. 阶段 A 的三个角色必须并行运行 — 绝不顺序执行。
2. 角色之间不互相调用。主代理在阶段 B 中合并。
3. 任何 GO 决策之前，回滚计划是强制性的。
4. 如果任何角色返回 Critical 发现，默认判定为 NO-GO，除非用户明确接受风险。
5. **仅在以下条件全部满足时跳过扇出：** 更改涉及 2 个文件或更少、diff 不超过 50 行，且不涉及认证、支付、数据访问或配置/环境。否则，默认执行扇出。`/ship` 为面向生产的更改而设计 — 当影响范围不可忽略时，即使 diff 看起来很小，也要运行并行审查。
