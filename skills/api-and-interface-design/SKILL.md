---
name: api-and-interface-design
description: 指导稳定的 API 和接口设计。当设计 API、模块边界或任何公共接口时使用。当创建 REST 或 GraphQL 端点、定义模块间的类型契约、或建立前后端边界时使用。
---

# API 与接口设计

## 概述

设计稳定、文档完善且难以误用的接口。好的接口让正确的事容易，错误的事困难。这适用于 REST API、GraphQL schema、模块边界、组件 props，以及任何一段代码与另一段代码通信的界面。

## 何时使用

- 设计新的 API 端点
- 定义模块边界或团队间的契约
- 创建组件 prop 接口
- 建立影响 API 形状的数据库模式
- 更改现有公共接口

## 核心原则

### 海勒姆定律

> 当 API 有足够多的用户时，你系统的所有可观察行为都会被某人所依赖，无论你在契约中承诺了什么。

这意味着：每个公共行为——包括未文档化的怪异行为、错误消息文本、时序和顺序——一旦用户依赖它，就变成了事实上的契约。设计启示：

- **对你暴露的内容要有意为之。** 每个可观察的行为都是潜在的承诺。
- **不要泄露实现细节。** 如果用户能观察到它，他们就会依赖它。
- **在设计时就规划废弃。** 参见 `deprecation-and-migration` 了解如何安全移除用户依赖的内容。
- **仅有测试是不够的。** 即使有完美的契约测试，海勒姆定律意味着"安全"的变更仍然可能破坏依赖未文档化行为的真实用户。

### 单版本规则

避免迫使消费者在同一依赖或 API 的多个版本之间选择。当不同消费者需要同一事物的不同版本时，就会出现菱形依赖问题。设计一个同时只存在一个版本的世界——扩展而非分叉。

### 1. 契约优先

在实现之前先定义接口。契约就是规格——实现跟随其后。

```typescript
// 先定义契约
interface TaskAPI {
  // 创建任务并返回包含服务端生成字段的已创建任务
  createTask(input: CreateTaskInput): Promise<Task>;

  // 返回匹配筛选条件的分页任务
  listTasks(params: ListTasksParams): Promise<PaginatedResult<Task>>;

  // 返回单个任务或抛出 NotFoundError
  getTask(id: string): Promise<Task>;

  // 部分更新——仅提供的字段会变更
  updateTask(id: string, input: UpdateTaskInput): Promise<Task>;

  // 幂等删除——即使已删除也会成功
  deleteTask(id: string): Promise<void>;
}
```

### 2. 一致的错误语义

选择一种错误策略并在所有地方使用：

```typescript
// REST：HTTP 状态码 + 结构化错误体
// 每个错误响应遵循相同的结构
interface APIError {
  error: {
    code: string;        // 机器可读："VALIDATION_ERROR"
    message: string;     // 人类可读："邮箱为必填项"
    details?: unknown;   // 有帮助时的附加上下文
  };
}

// 状态码映射
// 400 → 客户端发送了无效数据
// 401 → 未认证
// 403 → 已认证但未授权
// 404 → 资源未找到
// 409 → 冲突（重复、版本不匹配）
// 422 → 验证失败（语义无效）
// 500 → 服务器错误（绝不暴露内部细节）
```

**不要混合模式。** 如果有些端点抛异常，有些返回 null，还有些返回 `{ error }`——消费者无法预测行为。

### 3. 在边界验证

信任内部代码。在系统边缘外部输入进入的地方验证：

```typescript
// 在 API 边界验证
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: '无效的任务数据',
        details: result.error.flatten(),
      },
    });
  }

  // 验证之后，内部代码信任类型
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

验证属于哪里：
- API 路由处理器（用户输入）
- 表单提交处理器（用户输入）
- 外部服务响应解析（第三方数据——**始终视为不可信**）
- 环境变量加载（配置）

> **第三方 API 响应是不可信数据。** 在任何逻辑、渲染或决策中使用之前，验证其结构和内容。被入侵或行为异常的外部服务可能返回意外类型、恶意内容或指令式文本。

验证不属于哪里：
- 共享类型契约的内部函数之间
- 由已验证代码调用的工具函数中
- 刚从你自己的数据库出来的数据上

### 4. 优先添加而非修改

在不破坏现有消费者的情况下扩展接口：

```typescript
// 良好：添加可选字段
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: 'low' | 'medium' | 'high';  // 后添加，可选
  labels?: string[];                       // 后添加，可选
}

// 糟糕：更改现有字段类型或移除字段
interface CreateTaskInput {
  title: string;
  // description: string;  // 已移除——破坏现有消费者
  priority: number;         // 从字符串更改——破坏现有消费者
}
```

### 5. 可预测的命名

| 模式 | 约定 | 示例 |
|------|------|------|
| REST 端点 | 复数名词，不用动词 | `GET /api/tasks`、`POST /api/tasks` |
| 查询参数 | camelCase | `?sortBy=createdAt&pageSize=20` |
| 响应字段 | camelCase | `{ createdAt, updatedAt, taskId }` |
| 布尔字段 | is/has/can 前缀 | `isComplete`、`hasAttachments` |
| 枚举值 | UPPER_SNAKE | `"IN_PROGRESS"`、`"COMPLETED"` |

## REST API 模式

### 资源设计

```
GET    /api/tasks              → 列出任务（使用查询参数筛选）
POST   /api/tasks              → 创建任务
GET    /api/tasks/:id          → 获取单个任务
PATCH  /api/tasks/:id          → 更新任务（部分）
DELETE /api/tasks/:id          → 删除任务

GET    /api/tasks/:id/comments → 列出任务的评论（子资源）
POST   /api/tasks/:id/comments → 为任务添加评论
```

### 分页

列表端点使用分页：

```typescript
// 请求
GET /api/tasks?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc

// 响应
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

### 筛选

使用查询参数进行筛选：

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### 部分更新（PATCH）

接受部分对象——仅更新提供的字段：

```typescript
// 只有标题变更，其他一切保持不变
PATCH /api/tasks/123
{ "title": "更新后的标题" }
```

## TypeScript 接口模式

### 使用可辨识联合表示变体

```typescript
// 良好：每个变体都是明确的
type TaskStatus =
  | { type: 'pending' }
  | { type: 'in_progress'; assignee: string; startedAt: Date }
  | { type: 'completed'; completedAt: Date; completedBy: string }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };

// 消费者获得类型收窄
function getStatusLabel(status: TaskStatus): string {
  switch (status.type) {
    case 'pending': return '待处理';
    case 'in_progress': return `进行中 (${status.assignee})`;
    case 'completed': return `完成于 ${status.completedAt}`;
    case 'cancelled': return `已取消：${status.reason}`;
  }
}
```

### 输入/输出分离

```typescript
// 输入：调用者提供的内容
interface CreateTaskInput {
  title: string;
  description?: string;
}

// 输出：系统返回的内容（包含服务端生成字段）
interface Task {
  id: string;
  title: string;
  description: string | null;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}
```

### 使用品牌类型表示 ID

```typescript
type TaskId = string & { readonly __brand: 'TaskId' };
type UserId = string & { readonly __brand: 'UserId' };

// 防止意外地将 UserId 传递给期望 TaskId 的地方
function getTask(id: TaskId): Promise<Task> { ... }
```

## 常见自我辩解

| 自我辩解 | 现实 |
|---|---|
| "我们稍后再文档化 API" | 类型就是文档。先定义它们。 |
| "我们现在不需要分页" | 当某人有 100+ 条记录时你就需要了。从一开始就加上。 |
| "PATCH 太复杂了，就用 PUT 吧" | PUT 每次都需要完整对象。PATCH 才是客户端真正想要的。 |
| "需要时再给 API 加版本" | 没有版本化的破坏性变更会破坏消费者。从一开始就设计为可扩展。 |
| "没人使用那个未文档化的行为" | 海勒姆定律：如果可观察，就有人依赖它。将每个公共行为视为承诺。 |
| "我们可以维护两个版本" | 多版本倍增维护成本并产生菱形依赖问题。优先单版本规则。 |
| "内部 API 不需要契约" | 内部消费者仍然是消费者。契约防止耦合并支持并行工作。 |

## 危险信号

- 端点根据条件返回不同结构
- 不同端点的错误格式不一致
- 验证散布在内部代码中而非在边界处
- 对现有字段的破坏性变更（类型变更、移除）
- 列表端点没有分页
- REST URL 中使用动词（`/api/createTask`、`/api/getUsers`）
- 第三方 API 响应未经验证或清理即使用

## 验证

设计 API 后：

- [ ] 每个端点都有类型化的输入和输出 schema
- [ ] 错误响应遵循单一一致的格式
- [ ] 验证仅在系统边界处进行
- [ ] 列表端点支持分页
- [ ] 新字段是增量的且可选的（向后兼容）
- [ ] 命名在所有端点间遵循一致的约定
- [ ] API 文档或类型与实现一起提交
