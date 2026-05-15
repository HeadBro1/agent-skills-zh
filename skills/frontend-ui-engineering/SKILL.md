---
name: frontend-ui-engineering
description: 构建生产级质量的 UI。当构建或修改面向用户的界面时使用。当创建组件、实现布局、管理状态时，或当输出需要看起来和感觉上是生产级质量而非 AI 生成的时候使用。
---

# 前端 UI 工程

## 概述

构建可访问、高性能、视觉精致的生产级用户界面。目标是看起来像顶尖公司有设计意识的工程师构建的 UI——而不是 AI 生成的。这意味着真正遵循设计系统、适当的可访问性、深思熟虑的交互模式，没有通用的"AI 审美"。

## 何时使用

- 构建新的 UI 组件或页面
- 修改现有的面向用户的界面
- 实现响应式布局
- 添加交互性或状态管理
- 修复视觉或 UX 问题

## 组件架构

### 文件结构

将与组件相关的一切放在一起：

```
src/components/
  TaskList/
    TaskList.tsx          # 组件实现
    TaskList.test.tsx     # 测试
    TaskList.stories.tsx  # Storybook stories（如使用）
    use-task-list.ts      # 自定义 hook（如有复杂状态）
    types.ts              # 组件特定类型（如需要）
```

### 组件模式

**优先组合而非配置：**

```tsx
// 良好：可组合
<Card>
  <CardHeader>
    <CardTitle>任务</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// 避免：过度配置
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**保持组件聚焦：**

```tsx
// 良好：只做一件事
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**分离数据获取与展示：**

```tsx
// 容器：处理数据
export function TaskListContainer() {
  const { tasks, isLoading, error } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} />;
}

// 展示：处理渲染
export function TaskList({ tasks }: { tasks: Task[] }) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} />)}
    </ul>
  );
}
```

## 状态管理

**选择最简单的可行方案：**

```
本地状态（useState）              → 组件特定的 UI 状态
提升状态                          → 在 2-3 个兄弟组件间共享
Context                           → 主题、认证、语言环境（读多写少）
URL 状态（searchParams）          → 筛选、分页、可共享的 UI 状态
服务端状态（React Query, SWR）    → 带缓存的远程数据
全局 store（Zustand, Redux）      → 应用级共享的复杂客户端状态
```

**避免超过 3 层的 prop 传递。** 如果你通过不使用它们的组件传递 props，引入 context 或重构组件树。

## 设计系统遵循

### 避免 AI 审美

AI 生成的 UI 有可识别的模式。避免所有这些：

| AI 默认做法 | 为什么有问题 | 生产级质量 |
|---|---|---|
| 所有东西都用紫色/靛蓝色 | 模型默认使用视觉"安全"的调色板，使每个应用看起来一模一样 | 使用项目实际的颜色调色板 |
| 过度使用渐变 | 渐变增加视觉噪声，与大多数设计系统冲突 | 与设计系统匹配的扁平或微妙渐变 |
| 所有东西都圆角（rounded-2xl） | 最大圆角表示"友好"，但忽略了真实设计中圆角半径的层级 | 使用设计系统中一致的 border-radius |
| 通用 hero 区域 | 模板驱动的布局，与实际内容或用户需求无关 | 内容优先的布局 |
| Lorem ipsum 风格的文案 | 占位文本隐藏了真实内容揭示的布局问题（长度、换行、溢出） | 真实的占位内容 |
| 到处都是超大内边距 | 等量的宽大内边距破坏视觉层次，浪费屏幕空间 | 一致的间距比例 |
| 千篇一律的卡片网格 | 统一网格是忽略信息优先级和扫描模式的布局捷径 | 目的驱动的布局 |
| 阴影过重的设计 | 层叠阴影增加与内容竞争的深度，并在低端设备上减慢渲染 | 微妙或无阴影，除非设计系统指定 |

### 间距和布局

使用一致的间距比例。不要发明数值：

```css
/* 使用比例：0.25rem 增量（或项目使用的任何比例） */
/* 良好 */  padding: 1rem;      /* 16px */
/* 良好 */  gap: 0.75rem;       /* 12px */
/* 糟糕 */  padding: 13px;      /* 不在任何比例上 */
/* 糟糕 */  margin-top: 2.3rem; /* 不在任何比例上 */
```

### 排版

尊重类型层级：

```
h1 → 页面标题（每页一个）
h2 → 章节标题
h3 → 子章节标题
body → 默认文本
small → 次要/辅助文本
```

不要跳过标题级别。不要对非标题内容使用标题样式。

### 颜色

- 使用语义颜色令牌：`text-primary`、`bg-surface`、`border-default`——而非原始十六进制值
- 确保足够的对比度（普通文本 4.5:1，大文本 3:1）
- 不要仅依赖颜色传达信息（也使用图标、文本或图案）

## 可访问性（WCAG 2.1 AA）

每个组件必须满足以下标准：

### 键盘导航

```tsx
// 每个交互元素必须可通过键盘访问
<button onClick={handleClick}>点击我</button>        // ✓ 默认可聚焦
<div onClick={handleClick}>点击我</div>               // ✗ 不可聚焦
<div role="button" tabIndex={0} onClick={handleClick}    // ✓ 但优先使用 <button>
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  点击我
</div>
```

### ARIA 标签

```tsx
// 为缺少可见文本的交互元素添加标签
<button aria-label="关闭对话框"><XIcon /></button>

// 为表单输入添加标签
<label htmlFor="email">邮箱</label>
<input id="email" type="email" />

// 或在没有可见标签时使用 aria-label
<input aria-label="搜索任务" type="search" />
```

### 焦点管理

```tsx
// 内容变化时移动焦点
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  // 对话框打开时在内部捕获焦点
  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>关闭</button>
      {/* 对话框内容 */}
    </dialog>
  );
}
```

### 有意义的空状态和错误状态

```tsx
// 不要显示空白屏幕
function TaskList({ tasks }: { tasks: Task[] }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">暂无任务</h3>
        <p className="mt-1 text-sm text-muted">创建一个新任务开始吧。</p>
        <Button className="mt-4" onClick={onCreateTask}>创建任务</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## 响应式设计

先为移动端设计，然后扩展：

```tsx
// Tailwind：移动优先响应式
<div className="
  grid grid-cols-1      /* 移动端：单列 */
  sm:grid-cols-2        /* 小屏：2 列 */
  lg:grid-cols-3        /* 大屏：3 列 */
  gap-4
">
```

在以下断点测试：320px、768px、1024px、1440px。

## 加载和过渡

```tsx
// 骨架屏加载（内容区域不用旋转器）
function TaskListSkeleton() {
  return (
    <div className="space-y-3" aria-busy="true" aria-label="加载任务中">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// 乐观更新提升感知速度
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      queryClient.setQueryData(['tasks'], (old: Task[]) =>
        old.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
  });
}
```

## 另见

有关详细的可访问性要求和测试工具，参见 `references/accessibility-checklist.md`。

## 常见自我辩解

| 自我辩解 | 现实 |
|---|---|
| "可访问性是锦上添花" | 在许多司法管辖区这是法律要求，也是工程质量标准。 |
| "我们稍后再做响应式" | 改造响应式设计比从一开始构建难 3 倍。 |
| "设计还没定稿，所以先跳过样式" | 使用设计系统默认值。无样式的 UI 给审查者留下糟糕的第一印象。 |
| "这只是原型" | 原型会变成生产代码。把基础做对。 |
| "AI 审美暂时可以" | 它标志着低质量。从一开始就使用项目实际的设计系统。 |

## 危险信号

- 组件超过 200 行（拆分它们）
- 内联样式或任意像素值
- 缺少错误状态、加载状态或空状态
- 没有键盘导航测试
- 颜色作为状态的唯一指示器（红/绿没有文本或图标）
- 通用"AI 外观"（紫色渐变、超大卡片、模板布局）

## 验证

构建 UI 后：

- [ ] 组件渲染无控制台错误
- [ ] 所有交互元素可通过键盘访问（Tab 遍历页面）
- [ ] 屏幕阅读器能传达页面的内容和结构
- [ ] 响应式：在 320px、768px、1024px、1440px 下可用
- [ ] 加载、错误和空状态都已处理
- [ ] 遵循项目的设计系统（间距、颜色、排版）
- [ ] 开发工具或 axe-core 中无可访问性警告
