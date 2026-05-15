# agent-skills

这是 agent-skills 项目——一个面向 AI 编程代理的生产级工程技能集合。

## 项目结构

```
skills/       → 核心技能（每个目录一个 SKILL.md）
agents/       → 可复用的代理人格（code-reviewer、test-engineer、security-auditor）
hooks/        → 会话生命周期钩子
.claude/commands/ → 斜杠命令（/spec、/plan、/build、/test、/review、/code-simplify、/ship）
references/   → 补充清单（测试、性能、安全、无障碍）
docs/         → 各工具的设置指南
```

## 按阶段划分的技能

**定义：** interview-me、idea-refine、spec-driven-development
**规划：** planning-and-task-breakdown
**构建：** incremental-implementation、test-driven-development、context-engineering、source-driven-development、doubt-driven-development、frontend-ui-engineering、api-and-interface-design
**验证：** browser-testing-with-devtools、debugging-and-error-recovery
**审查：** code-review-and-quality、code-simplification、security-and-hardening、performance-optimization
**发布：** git-workflow-and-versioning、ci-cd-and-automation、deprecation-and-migration、documentation-and-adrs、shipping-and-launch

## 约定

- 每个技能位于 `skills/<name>/SKILL.md`
- YAML frontmatter 包含 `name` 和 `description` 字段
- description 以技能的功能开头（第三人称），后跟触发条件（"Use when..."）
- 每个技能包含：概述、使用时机、流程、常见合理化借口、红旗、验证
- 参考资料放在 `references/` 中，不在技能目录内
- 仅当内容超过 100 行时才创建支撑文件

## 命令

- `npm test` — 不适用（这是一个文档项目）
- 验证：检查所有 SKILL.md 文件是否具有有效的 YAML frontmatter，包含 name 和 description

## 边界

- 始终：为新技能遵循 skill-anatomy.md 格式
- 绝不：添加模糊建议而非可操作流程的技能
- 绝不：在技能之间重复内容——应引用其他技能
