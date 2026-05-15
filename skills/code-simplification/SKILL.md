---
name: code-simplification
description: 为清晰而简化代码。在不改变行为的前提下重构代码以提升清晰度时使用。当代码能工作但比应有的更难阅读、维护或扩展时使用。在审查积累了不必要复杂性的代码时使用。
---

# 代码简化

> 灵感来自 [Claude Code Simplifier 插件](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)。此处改编为模型无关的、流程驱动的技能，适用于任何 AI 编码代理。

## 概述

通过降低复杂性来简化代码，同时保持完全相同的行为。目标不是更少的行数——而是让代码更容易阅读、理解、修改和调试。每个简化都必须通过一个简单的测试："新团队成员是否比原来更快地理解这个？"

## 何时使用

- 功能完成且测试通过后，但实现感觉比需要的更重
- 代码审查中标记了可读性或复杂性问题时
- 遇到深层嵌套逻辑、长函数或不清晰的命名时
- 重构在时间压力下编写的代码时
- 整合分散在文件中的相关逻辑时
- 合并引入了重复或不一致的更改后

**何时不应使用：**

- 代码已经清晰可读——不要为了简化而简化
- 你还不理解代码在做什么——先理解再简化
- 代码是性能关键的，"更简单"的版本会明显更慢
- 你即将完全重写模块——简化一次性代码浪费精力

## 五项原则

### 1. 完全保持行为

不要改变代码做了什么——只改变它如何表达。所有输入、输出、副作用、错误行为和边界情况必须保持一致。如果你不确定某个简化是否保持了行为，就不要做。

```
每次更改前都要问：
→ 这对每个输入是否产生相同的输出？
→ 这是否保持了相同的错误行为？
→ 这是否保持了相同的副作用和顺序？
→ 所有现有测试是否无需修改就能通过？
```

### 2. 遵循项目约定

简化意味着让代码更符合代码库的风格，而非强加外部偏好。简化之前：

```
1. 阅读 CLAUDE.md / 项目约定
2. 研究相邻代码如何处理类似模式
3. 匹配项目的风格：
   - 导入排序和模块系统
   - 函数声明风格
   - 命名约定
   - 错误处理模式
   - 类型注解深度
```

破坏项目一致性的简化不是简化——而是折腾。

### 3. 清晰优于巧妙

当紧凑版本需要停顿思考才能解析时，显式代码优于紧凑代码。

```typescript
// 不清晰：密集的三元链
const label = isNew ? 'New' : isUpdated ? 'Updated' : isArchived ? 'Archived' : 'Active';

// 清晰：可读的映射
function getStatusLabel(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  if (item.isArchived) return 'Archived';
  return 'Active';
}
```

```typescript
// 不清晰：链式 reduce 搭配内联逻辑
const result = items.reduce((acc, item) => ({
  ...acc,
  [item.id]: { ...acc[item.id], count: (acc[item.id]?.count ?? 0) + 1 }
}), {});

// 清晰：命名的中间步骤
const countById = new Map<string, number>();
for (const item of items) {
  countById.set(item.id, (countById.get(item.id) ?? 0) + 1);
}
```

### 4. 保持平衡

简化有一种失败模式：过度简化。注意这些陷阱：

- **过度内联** — 移除一个给概念命名的辅助函数会使调用处更难阅读
- **合并不相关逻辑** — 两个简单函数合并成一个复杂函数并不更简单
- **移除"不必要"的抽象** — 有些抽象是为了可扩展性或可测试性而存在，而非因为复杂性
- **优化行数** — 更少的行不是目标；更容易理解才是

### 5. 限定在更改范围内

默认只简化最近修改的代码。除非被明确要求扩大范围，否则避免顺手重构无关代码。无范围的简化会在 diff 中制造噪音并有意外回归的风险。

## 简化流程

### 步骤 1：理解后再动手（切斯特顿围栏）

在更改或移除任何东西之前，理解它为什么存在。这就是切斯特顿围栏：如果你看到路上有一道围栏但不理解它为什么在那里，不要拆掉它。先理解原因，再判断原因是否仍然适用。

```
简化之前，先回答：
- 这段代码的职责是什么？
- 什么调用了它？它调用了什么？
- 边界情况和错误路径是什么？
- 是否有定义预期行为的测试？
- 为什么可能这样编写？（性能？平台约束？历史原因？）
- 检查 git blame：这段代码的原始上下文是什么？
```

如果你无法回答这些问题，你还没准备好简化。先阅读更多上下文。

### 步骤 2：识别简化机会

扫描以下模式——每个都是具体信号，而非模糊的感觉：

**结构复杂性：**

| 模式 | 信号 | 简化方式 |
|---------|--------|----------------|
| 深层嵌套（3+ 层） | 控制流难以跟踪 | 提取条件为守卫子句或辅助函数 |
| 长函数（50+ 行） | 多重职责 | 拆分为具有描述性名称的聚焦函数 |
| 嵌套三元表达式 | 需要心理栈来解析 | 替换为 if/else 链、switch 或查找对象 |
| 布尔参数标志 | `doThing(true, false, true)` | 替换为选项对象或独立函数 |
| 重复条件判断 | 多处相同的 `if` 检查 | 提取为命名良好的谓词函数 |

**命名与可读性：**

| 模式 | 信号 | 简化方式 |
|---------|--------|----------------|
| 泛化命名 | `data`、`result`、`temp`、`val`、`item` | 重命名为描述内容的名称：`userProfile`、`validationErrors` |
| 缩写命名 | `usr`、`cfg`、`btn`、`evt` | 使用完整单词，除非缩写是通用的（`id`、`url`、`api`） |
| 误导性命名 | 名为 `get` 的函数也修改了状态 | 重命名以反映实际行为 |
| 解释"做什么"的注释 | `count++` 上方的 `// 递增计数器` | 删除注释——代码已经足够清晰 |
| 解释"为什么"的注释 | `// 重试是因为 API 在高负载下不稳定` | 保留这些——它们承载了代码无法表达的意图 |

**冗余：**

| 模式 | 信号 | 简化方式 |
|---------|--------|----------------|
| 重复逻辑 | 多处相同的 5+ 行代码 | 提取为共享函数 |
| 死代码 | 不可达分支、未使用变量、注释掉的代码块 | 移除（确认确实已死后） |
| 不必要的抽象 | 不增加价值的包装器 | 内联包装器，直接调用底层函数 |
| 过度工程化模式 | 工厂的工厂、只有一种策略的策略模式 | 替换为简单的直接方式 |
| 冗余类型断言 | 强制转换为已推断的类型 | 移除断言 |

### 步骤 3：增量应用更改

一次做一个简化。每次更改后运行测试。**将重构更改与功能或缺陷修复更改分开提交。** 一个既重构又添加功能的 PR 是两个 PR——拆分它们。

```
对于每个简化：
1. 做出更改
2. 运行测试套件
3. 如果测试通过 → 提交（或继续下一个简化）
4. 如果测试失败 → 回滚并重新考虑
```

避免将多个简化批量到一个未测试的更改中。如果出了问题，你需要知道是哪个简化导致的。

**500 行规则：** 如果重构会触及超过 500 行，投资于自动化（codemod、sed 脚本、AST 转换）而非手动修改。那个规模的手动编辑容易出错且审查起来令人疲惫。

### 步骤 4：验证结果

所有简化完成后，退后一步评估整体：

```
对比前后：
- 简化版本是否真的更容易理解？
- 你是否引入了与代码库不一致的新模式？
- diff 是否干净且可审查？
- 团队成员会批准这个更改吗？
```

如果"简化"版本更难理解或审查，回滚。并非每个简化尝试都会成功。

## 语言特定指导

### TypeScript / JavaScript

```typescript
// 简化：不必要的 async 包装
// 之前
async function getUser(id: string): Promise<User> {
  return await userService.findById(id);
}
// 之后
function getUser(id: string): Promise<User> {
  return userService.findById(id);
}

// 简化：冗长的条件赋值
// 之前
let displayName: string;
if (user.nickname) {
  displayName = user.nickname;
} else {
  displayName = user.fullName;
}
// 之后
const displayName = user.nickname || user.fullName;

// 简化：手动数组构建
// 之前
const activeUsers: User[] = [];
for (const user of users) {
  if (user.isActive) {
    activeUsers.push(user);
  }
}
// 之后
const activeUsers = users.filter((user) => user.isActive);

// 简化：冗余的布尔返回
// 之前
function isValid(input: string): boolean {
  if (input.length > 0 && input.length < 100) {
    return true;
  }
  return false;
}
// 之后
function isValid(input: string): boolean {
  return input.length > 0 && input.length < 100;
}
```

### Python

```python
# 简化：冗长的字典构建
# 之前
result = {}
for item in items:
    result[item.id] = item.name
# 之后
result = {item.id: item.name for item in items}

# 简化：嵌套条件与提前返回
# 之前
def process(data):
    if data is not None:
        if data.is_valid():
            if data.has_permission():
                return do_work(data)
            else:
                raise PermissionError("No permission")
        else:
            raise ValueError("Invalid data")
    else:
        raise TypeError("Data is None")
# 之后
def process(data):
    if data is None:
        raise TypeError("Data is None")
    if not data.is_valid():
        raise ValueError("Invalid data")
    if not data.has_permission():
        raise PermissionError("No permission")
    return do_work(data)
```

### React / JSX

```tsx
// 简化：冗长的条件渲染
// 之前
function UserBadge({ user }: Props) {
  if (user.isAdmin) {
    return <Badge variant="admin">Admin</Badge>;
  } else {
    return <Badge variant="default">User</Badge>;
  }
}
// 之后
function UserBadge({ user }: Props) {
  const variant = user.isAdmin ? 'admin' : 'default';
  const label = user.isAdmin ? 'Admin' : 'User';
  return <Badge variant={variant}>{label}</Badge>;
}

// 简化：通过中间组件逐层传递 props
// 之前 — 考虑 context 或组合模式是否更好地解决这个问题。
// 这是一个判断调用 — 标记它，不要自动重构。
```

## 常见借口

| 借口 | 现实 |
|---|---|
| "能跑就行，不用动它" | 难以阅读的可运行代码在出问题时也难以修复。现在简化为每次未来更改节省时间。 |
| "行数少就一定更简单" | 1 行嵌套三元不比 5 行 if/else 更简单。简洁性关乎理解速度，而非行数。 |
| "我顺便把这个不相关的代码也简化一下" | 无范围的简化制造嘈杂的 diff 并在你不打算更改的代码中引入回归风险。保持聚焦。 |
| "类型让它自文档化" | 类型记录结构，而非意图。一个命名良好的函数解释*为什么*比类型签名解释*什么*更好。 |
| "这个抽象以后可能有用" | 不要保留推测性的抽象。如果现在没用到，就是没有价值的复杂性。移除它，需要时再加回来。 |
| "原作者一定有理由这样写" | 也许有。检查 git blame——应用切斯特顿围栏。但累积的复杂性往往没有理由；它只是在压力下迭代的残留物。 |
| "我在添加这个功能时顺便重构" | 将重构与功能开发分开。混合的更改更难审查、回滚和在历史中理解。 |

## 危险信号

- 简化后需要修改测试才能通过（你可能改变了行为）
- "简化"后的代码比原来更长更难理解
- 重命名以匹配你的偏好而非项目约定
- 因为"让代码更干净"而移除错误处理
- 简化你未完全理解的代码
- 将多个简化批量到一个难以审查的大提交中
- 在未被要求的情况下重构当前任务范围之外的代码

## 验证

完成简化后：

- [ ] 所有现有测试无需修改即可通过
- [ ] 构建成功且无新警告
- [ ] Linter/格式化器通过（无风格回归）
- [ ] 每个简化都是可审查的增量更改
- [ ] diff 干净——没有混入不相关的更改
- [ ] 简化后的代码遵循项目约定（对照 CLAUDE.md 或等效文件检查）
- [ ] 没有错误处理被移除或削弱
- [ ] 没有留下死代码（未使用的导入、不可达分支）
- [ ] 团队成员或审查代理会批准此更改为净改进
