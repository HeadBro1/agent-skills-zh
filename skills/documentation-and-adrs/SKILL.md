---
name: documentation-and-adrs
description: 记录决策与文档。在做出架构决策、变更公共 API、发布功能时使用，或当需要记录未来工程师和代理理解代码库所需的上下文时使用。
---

# 文档与 ADR

## 概述

记录决策，而不仅仅是代码。最有价值的文档捕获的是*为什么*——导致某个决策的上下文、约束和权衡。代码展示了*构建了什么*；文档解释了*为什么这样构建*以及*考虑了哪些替代方案*。这个上下文对于未来在代码库中工作的人类和代理至关重要。

## 何时使用

- 做出重大架构决策
- 在竞争方案之间做选择
- 添加或变更公共 API
- 发布改变用户行为的功能
- 为新团队成员（或代理）介绍项目
- 当你发现自己反复解释同一件事时

**何时不使用：** 不要为显而易见的代码写文档。不要添加只是复述代码的注释。不要为一次性原型写文档。

## 架构决策记录（ADR）

ADR 捕获重大技术决策背后的推理。它们是你能写的最高价值的文档。

### 何时写 ADR

- 选择框架、库或主要依赖
- 设计数据模型或数据库 schema
- 选择认证策略
- 决定 API 架构（REST vs. GraphQL vs. tRPC）
- 在构建工具、托管平台或基础设施之间做选择
- 任何回退成本高昂的决策

### ADR 模板

将 ADR 存储在 `docs/decisions/` 中，使用顺序编号：

```markdown
# ADR-001: 使用 PostgreSQL 作为主数据库

## 状态
已接受 | 被 ADR-XXX 取代 | 已废弃

## 日期
2025-01-15

## 上下文
我们需要为任务管理应用选择主数据库。关键需求：
- 关系型数据模型（用户、任务、团队之间存在关联关系）
- 任务状态变更需要 ACID 事务
- 支持任务内容的全文搜索
- 可用的托管服务（小团队，运维能力有限）

## 决策
使用 PostgreSQL 配合 Prisma ORM。

## 考虑的替代方案

### MongoDB
- 优点：灵活的 schema，易于上手
- 缺点：我们的数据本质上是关系型的；需要手动管理关联关系
- 否决原因：在文档数据库中存储关系数据会导致复杂连接或数据冗余

### SQLite
- 优点：零配置，嵌入式，读取速度快
- 缺点：有限的并发写入支持，无生产环境托管服务
- 否决原因：不适合生产环境的多用户 Web 应用

### MySQL
- 优点：成熟，广泛支持
- 缺点：PostgreSQL 有更好的 JSON 支持、全文搜索和生态工具
- 否决原因：PostgreSQL 更符合我们的功能需求

## 后果
- Prisma 提供类型安全的数据库访问和迁移管理
- 可以使用 PostgreSQL 的全文搜索，无需添加 Elasticsearch
- 团队需要 PostgreSQL 知识（标准技能，低风险）
- 托管在托管服务上（Supabase、Neon 或 RDS）
```

### ADR 生命周期

```
提议中 → 已接受 →（被取代 或 已废弃）
```

- **不要删除旧 ADR。** 它们捕获历史上下文。
- 当决策变更时，写一个引用并取代旧 ADR 的新 ADR。

## 内联文档

### 何时写注释

注释*为什么*，而非*做了什么*：

```typescript
// 坏的做法：复述代码
// 将计数器加 1
counter += 1;

// 好的做法：解释不明显的意图
// 限流使用滑动窗口——在窗口边界重置计数器，
// 而非固定时间表，以防止窗口边缘的突发攻击
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

### 何时不写注释

```typescript
// 不要为自解释的代码写注释
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// 不要留下应该现在就做的 TODO 注释
// TODO: 添加错误处理  ← 直接添加

// 不要留下被注释掉的代码
// const oldImplementation = () => { ... }  ← 删除它，git 有历史
```

### 记录已知陷阱

```typescript
/**
 * 重要：此函数必须在首次渲染前调用。
 * 如果在水合后调用，会导致无样式内容闪烁，
 * 因为 SSR 期间主题上下文不可用。
 *
 * 完整设计原理见 ADR-003。
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API 文档

对于公共 API（REST、GraphQL、库接口）：

### 内联类型文档（TypeScript 首选）

```typescript
/**
 * 创建新任务。
 *
 * @param input - 任务创建数据（标题必填，描述可选）
 * @returns 创建的任务，包含服务端生成的 ID 和时间戳
 * @throws {ValidationError} 如果标题为空或超过 200 个字符
 * @throws {AuthenticationError} 如果用户未认证
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

### OpenAPI / Swagger 用于 REST API

```yaml
paths:
  /api/tasks:
    post:
      summary: 创建任务
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: 任务已创建
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: 验证错误
```

## README 结构

每个项目都应有覆盖以下内容的 README：

```markdown
# 项目名称

一段话描述此项目做什么。

## 快速开始
1. 克隆仓库
2. 安装依赖：`npm install`
3. 设置环境：`cp .env.example .env`
4. 运行开发服务器：`npm run dev`

## 命令
| 命令 | 描述 |
|---------|-------------|
| `npm run dev` | 启动开发服务器 |
| `npm test` | 运行测试 |
| `npm run build` | 生产构建 |
| `npm run lint` | 运行 linter |

## 架构
项目结构和关键设计决策的简要概述。
链接到 ADR 了解详情。

## 贡献
如何贡献、编码规范、PR 流程。
```

## 变更日志维护

对于已发布功能：

```markdown
# 变更日志

## [1.2.0] - 2025-01-20
### 新增
- 任务共享：用户可以与团队成员共享任务 (#123)
- 任务分配的邮件通知 (#124)

### 修复
- 快速点击创建按钮时出现重复任务 (#125)

### 变更
- 任务列表现在每页加载 50 条（原为 20 条）以改善用户体验 (#126)
```

## 面向代理的文档

针对 AI 代理上下文的特殊考虑：

- **CLAUDE.md / 规则文件** — 记录项目约定以便代理遵循
- **规格文件** — 保持规格更新以便代理构建正确的东西
- **ADR** — 帮助代理理解过去决策的原因（防止重新决策）
- **内联陷阱** — 防止代理掉入已知陷阱

## 常见自我辩解

| 自我辩解 | 现实 |
|---|---|
| "代码是自文档化的" | 代码展示了做了什么。它不展示为什么、拒绝了哪些替代方案、或适用什么约束。 |
| "API 稳定后再写文档" | 文档化后 API 更快稳定。文档是设计的第一次测试。 |
| "没人看文档" | 代理会看。未来的工程师会看。三个月后的你会看。 |
| "ADR 是额外开销" | 10 分钟的 ADR 能防止 6 个月后关于同一决策的 2 小时争论。 |
| "注释会过时" | 关于*为什么*的注释是稳定的。关于*做了什么*的注释会过时——这就是为什么只写前者。 |

## 危险信号

- 架构决策没有书面理由
- 公共 API 没有文档或类型
- README 不解释如何运行项目
- 被注释掉的代码而非删除
- TODO 注释已经存在数周
- 有重大架构选择的项目没有 ADR
- 文档复述代码而非解释意图

## 验证

文档编写后：

- [ ] 所有重大架构决策都有 ADR
- [ ] README 覆盖快速开始、命令和架构概述
- [ ] API 函数有参数和返回类型文档
- [ ] 已知陷阱在关键位置内联记录
- [ ] 没有被注释掉的代码
- [ ] 规则文件（CLAUDE.md 等）是最新的和准确的
