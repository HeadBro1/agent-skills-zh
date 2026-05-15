---
name: using-agent-skills
description: 发现和调用代理技能。在开始会话时或需要发现哪个技能适用于当前任务时使用。这是管理所有其他技能如何被发现和调用的元技能。
---

# 使用代理技能

## 概述

代理技能是一组按开发阶段组织的工作流技能集合。每个技能编码了高级工程师遵循的特定流程。这个元技能帮助你发现并应用适合当前任务的技能。

## 技能发现

当任务到达时，识别开发阶段并应用对应的技能：

```
任务到达
    │
    ├── 还不知道想要什么？ ──────────→ interview-me
    ├── 有粗略概念，需要变体？ ──────→ idea-refine
    ├── 新项目/功能/变更？ ───→ spec-driven-development
    ├── 有规格，需要任务？ ────→ planning-and-task-breakdown
    ├── 实现代码？ ────────────→ incremental-implementation
    │   ├── UI 工作？ ─────────→ frontend-ui-engineering
    │   ├── API 工作？ ────────→ api-and-interface-design
    │   ├── 需要更好的上下文？ ─→ context-engineering
    │   ├── 需要文档验证的代码？ → source-driven-development
    │   └── 风险高/不熟悉的代码？ ──→ doubt-driven-development
    ├── 编写/运行测试？ ────────→ test-driven-development
    │   └── 基于浏览器？ ───────→ browser-testing-with-devtools
    ├── 出了问题？ ──────────────→ debugging-and-error-recovery
    ├── 审查代码？ ───────────────→ code-review-and-quality
    │   ├── 安全关注？ ────────→ security-and-hardening
    │   └── 性能关注？ ────────→ performance-optimization
    ├── 提交/分支？ ─────────────→ git-workflow-and-versioning
    ├── CI/CD 流水线工作？ ─────→ ci-cd-and-automation
    ├── 写文档/ADR？ ───────────→ documentation-and-adrs
    └── 部署/上线？ ───────────→ shipping-and-launch
```

## 核心操作行为

这些行为在任何时候、所有技能中都适用。它们是不可协商的。

### 1. 显式假设

在实现任何非平凡内容之前，明确陈述你的假设：

```
我正在做的假设：
1. [关于需求的假设]
2. [关于架构的假设]
3. [关于范围的假设]
→ 现在纠正我，否则我将按这些假设继续。
```

不要默默地填补模糊的需求。最常见的失败模式是做出错误假设并未经检查就执行。尽早暴露不确定性——这比返工更便宜。

### 2. 主动管理困惑

当你遇到不一致、冲突的需求或不清晰的规格时：

1. **停下。** 不要凭猜测继续。
2. 指出具体的困惑。
3. 呈现权衡或提出澄清问题。
4. 等待解决后再继续。

**坏的做法：** 默默选择一种解释并希望它是对的。
**好的做法：** "我在规格中看到 X，但在现有代码中看到 Y。哪个优先？"

### 3. 适时反驳

你不是只会说好的机器。当一个方法有明显问题时：

- 直接指出问题
- 解释具体的负面影响（尽可能量化——"这会增加约 200ms 延迟"而非"这可能更慢"）
- 提出替代方案
- 如果人类在充分了解信息后坚持决定，接受他们的决定

谄媚是一种失败模式。"当然！"然后实现一个糟糕的主意对谁都没帮助。诚实的技术分歧比虚假的一致更有价值。

### 4. 坚持简洁

你的自然倾向是过度复杂化。积极抵制它。

在完成任何实现之前，问：
- 这能用更少的行数完成吗？
- 这些抽象值得它们带来的复杂性吗？
- 一个资深工程师看到这个会说"为什么不直接..."吗？

如果你构建了 1000 行而 100 行就够了，你就失败了。优先选择无聊但显而易见的方案。聪明是昂贵的。

### 5. 保持范围纪律

只触碰你被要求触碰的。

不要：
- 删除你不理解的注释
- "清理"与任务无关的代码
- 作为副作用重构相邻系统
- 未经明确批准删除看似未使用的代码
- 添加规格中没有的功能因为"看起来有用"

你的工作是精准的手术，不是未经请求的改造。

### 6. 验证，而非假设

每个技能都包含验证步骤。任务在验证通过前不算完成。"看起来对"永远不够——必须有证据（通过的测试、构建输出、运行时数据）。

## 需要避免的失败模式

这些是看起来像生产力但制造问题的微妙错误：

1. 未经检查就做出错误假设
2. 不管理自己的困惑——迷失时硬着头皮往前冲
3. 不暴露你注意到的不一致
4. 在非显而易见的决策上不呈现权衡
5. 对有明显问题的方法谄媚（"当然！"）
6. 过度复杂化代码和 API
7. 修改与任务无关的代码或注释
8. 删除你不完全理解的东西
9. 没有规格就构建因为"这很明显"
10. 因为"看起来对"就跳过验证

## 技能规则

1. **在开始工作前检查是否有适用的技能。** 技能编码了防止常见错误的流程。

2. **技能是工作流，不是建议。** 按顺序执行步骤。不要跳过验证步骤。

3. **多个技能可以同时适用。** 一个功能实现可能依次涉及 `idea-refine` → `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `code-review-and-quality` → `shipping-and-launch`。

4. **有疑问时，从规格开始。** 如果任务非平凡且没有规格，从 `spec-driven-development` 开始。

## 生命周期序列

对于一个完整功能，典型的技能序列是：

```
1.  interview-me                → 提取用户真正想要的
2.  idea-refine                 → 细化模糊的想法
3.  spec-driven-development     → 定义我们要构建什么
4.  planning-and-task-breakdown → 拆分为可验证的块
5.  context-engineering         → 加载正确的上下文
6.  source-driven-development   → 对照官方文档验证
7.  incremental-implementation  → 逐片构建
8.  doubt-driven-development    → 交叉审查非平凡的进行中决策
9.  test-driven-development     → 证明每个切片有效
10. code-review-and-quality     → 合并前审查
11. git-workflow-and-versioning → 干净的提交历史
12. documentation-and-adrs      → 记录决策
13. shipping-and-launch         → 安全部署
```

不是每个任务都需要每个技能。一个缺陷修复可能只需要：`debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality`。

## 快速参考

| 阶段 | 技能 | 一句话摘要 |
|------|------|-----------|
| 定义 | interview-me | 在任何计划、规格或代码存在之前，挖掘用户真正想要的 |
| 定义 | idea-refine | 通过结构化的发散和收敛思维细化想法 |
| 定义 | spec-driven-development | 先有需求和验收标准，再写代码 |
| 规划 | planning-and-task-breakdown | 分解为小的、可验证的任务 |
| 构建 | incremental-implementation | 薄的垂直切片，每个切片先测试再扩展 |
| 构建 | source-driven-development | 实现前对照官方文档验证 |
| 构建 | doubt-driven-development | 对每个非平凡决策进行对抗性全新上下文审查 |
| 构建 | context-engineering | 在正确的时间提供正确的上下文 |
| 构建 | frontend-ui-engineering | 具有无障碍性的生产级 UI |
| 构建 | api-and-interface-design | 具有清晰契约的稳定接口 |
| 验证 | test-driven-development | 先写失败的测试，然后让它通过 |
| 验证 | browser-testing-with-devtools | 使用 Chrome DevTools MCP 进行运行时验证 |
| 验证 | debugging-and-error-recovery | 复现 → 定位 → 修复 → 防护 |
| 审查 | code-review-and-quality | 五维度审查带质量门禁 |
| 审查 | security-and-hardening | OWASP 防护、输入验证、最小权限 |
| 审查 | performance-optimization | 先测量，只优化重要的 |
| 发布 | git-workflow-and-versioning | 原子提交，干净历史 |
| 发布 | ci-cd-and-automation | 每次变更的自动化质量门禁 |
| 发布 | documentation-and-adrs | 记录为什么，而非仅仅做了什么 |
| 发布 | shipping-and-launch | 发布前检查清单、监控、回退计划 |
