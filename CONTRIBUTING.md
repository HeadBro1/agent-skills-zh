# 贡献 Agent Skills

感谢你有兴趣贡献！本项目是一个面向 AI 编程代理的生产级工程技能集合。

## 添加新技能

1. 在 `skills/` 下创建一个 kebab-case 名称的目录
2. 按照 [docs/skill-anatomy.md](docs/skill-anatomy.md) 中的格式添加 `SKILL.md`
3. 包含带有 `name` 和 `description` 字段的 YAML frontmatter
4. 确保 `description` 以技能的功能开头（第三人称），然后包含一个或多个 `Use when` 触发条件

### 技能质量标准

技能应该是：

- **具体的**——可操作的步骤，而非模糊的建议
- **可验证的**——有明确退出标准和证据要求
- **经过实战检验的**——基于真实工程工作流，而非理论理想
- **精简的**——仅包含正确引导代理所需的内容

### 结构

每个新技能必须包含：

- 技能目录中的 `SKILL.md`
- 带有有效 `name` 和 `description` 的 YAML frontmatter

新技能通常应遵循标准结构：

- **概述**——本技能做什么及其重要性
- **使用时机**——触发条件
- **流程**——逐步工作流
- **常见合理化借口**——代理跳过步骤时使用的借口及反驳
- **红旗**——技能被错误应用的警告信号
- **验证**——如何确认技能被正确应用

上述 frontmatter 字段是必需的。章节结构是推荐模式：等效的标题如 `How It Works`、`Workflow` 或 `Core Process` 也可以，只要它们保留相同的意图并保持技能易于遵循。

### 不要做的事

- 不要在技能之间重复内容——应引用其他技能
- 不要添加模糊建议而非可操作流程的技能
- 除非内容超过 100 行，否则不要创建支撑文件
- 不要仅为了匹配其他技能而创建空的 `scripts/` 目录——仅在技能包含可运行辅助脚本时才添加 `scripts/`
- 不要将参考材料放在技能目录内——应使用 `references/`

## 修改现有技能

- 保持变更聚焦和最小化
- 保留现有结构和语调
- 编辑后确保 YAML frontmatter 仍然有效

## 测试钩子

会话启动钩子（`hooks/session-start.sh`）将 `using-agent-skills` 元技能注入到每个新的 Claude Code 会话中。`hooks/session-start-test.sh` 中的回归测试验证钩子的 JSON 负载——包括 `jq` 可用和不可用两种情况。

在提交任何涉及以下内容的 PR 之前运行它：

- `hooks/session-start.sh`
- `skills/using-agent-skills/SKILL.md`（钩子嵌入的元技能内容）

```bash
bash hooks/session-start-test.sh
```

预期输出：`session-start JSON payload OK`。脚本在任何断言失败时以非零退出码退出。

### 复现无 jq 回退

当 `jq` 不在 `PATH` 上时，钩子会优雅降级为 `INFO` 优先级的负载。要在本地测试该分支，在测试调用时从 `PATH` 中移除 `jq` 所在的目录：

```bash
JQ_DIR=$(dirname "$(command -v jq)")
PATH=$(echo "$PATH" | tr ':' '\n' | grep -v "^${JQ_DIR}$" | tr '\n' ':' | sed 's/:$//') \
  bash hooks/session-start-test.sh
```

当 `jq` 位于自己的目录中时（例如 Homebrew 的 `/opt/homebrew/bin`，手动安装的 `/usr/local/bin`），此方法可以正常工作。如果你的 `jq` 与测试依赖的其他工具共享系统 bin 目录（如 `/usr/bin` 中的 `mktemp`），更简单的方法是通过单独的包管理器安装 `jq`，使其拥有自己的 bin 目录，然后重新运行。

钩子的 `command -v jq` 检查在精简的 `PATH` 下会失败，`INFO` 优先级回退将运行，测试将断言 `jq is required` 引导消息而非正常负载。

## 报告问题

如果你发现以下情况，请提交 issue：

- 技能给出了不正确或过时的指导
- 缺少对常见工程工作流的覆盖
- 技能之间存在不一致

## 许可证

通过贡献，你同意你的贡献将在 MIT 许可证下授权。
