---
name: performance-optimization
description: 优化应用性能。在存在性能要求、怀疑性能回归或需要改善 Core Web Vitals 或加载时间时使用。在分析揭示需要修复的瓶颈时使用。
---

# 性能优化

## 概述

先测量再优化。没有测量的性能工作就是猜测——而猜测会导致过早优化，增加复杂性却不改善关键指标。先分析，识别实际瓶颈，修复它，再测量。只优化测量证明重要的东西。

## 何时使用

- 规范中存在性能要求（加载时间预算、响应时间 SLA）
- 用户或监控报告了缓慢行为
- Core Web Vitals 分数低于阈值
- 你怀疑某个更改引入了回归
- 构建处理大数据集或高流量的功能

**何时不应使用：** 在你有问题证据之前不要优化。过早优化增加的复杂性成本超过它获得的性能收益。

## Core Web Vitals 目标

| 指标 | 好 | 需要改进 | 差 |
|--------|------|-------------------|------|
| **LCP**（Largest Contentful Paint） | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| **INP**（Interaction to Next Paint） | ≤ 200ms | ≤ 500ms | > 500ms |
| **CLS**（Cumulative Layout Shift） | ≤ 0.1 | ≤ 0.25 | > 0.25 |

## 优化工作流

```
1. 测量  → 用真实数据建立基线
2. 识别 → 找到实际瓶颈（而非假设的）
3. 修复  → 解决特定瓶颈
4. 验证  → 再次测量，确认改善
5. 防护  → 添加监控或测试防止回归
```

### 步骤 1：测量

两种互补方法——都使用：

- **合成（Lighthouse、DevTools Performance 标签）：** 受控条件，可重现。最适合 CI 回归检测和隔离特定问题。
- **RUM（web-vitals 库、CrUX）：** 真实条件下的真实用户数据。验证修复是否真正改善了用户体验所必需。

**前端：**
```bash
# 合成：Chrome DevTools 中的 Lighthouse（或 CI）
# Chrome DevTools → Performance 标签 → 录制
# Chrome DevTools MCP → 性能追踪

# RUM：代码中的 Web Vitals 库
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```

**后端：**
```bash
# 响应时间日志
# 应用性能监控（APM）
# 带计时的数据库查询日志

# 简单计时
console.time('db-query');
const result = await db.query(...);
console.timeEnd('db-query');
```

### 从哪里开始测量

根据症状决定先测量什么：

```
什么慢？
├── 首次页面加载
│   ├── 包体积大？ --> 测量包大小，检查代码分割
│   ├── 服务器响应慢？ --> 在 DevTools Network 瀑布图中测量 TTFB
│   │   ├── DNS 长？ --> 为已知来源添加 dns-prefetch / preconnect
│   │   ├── TCP/TLS 长？ --> 启用 HTTP/2，检查边缘部署，keep-alive
│   │   └── 等待（服务器）长？ --> 分析后端，检查查询和缓存
│   └── 渲染阻塞资源？ --> 检查网络瀑布图中的 CSS/JS 阻塞
├── 交互感觉迟钝
│   ├── 点击时 UI 冻结？ --> 分析主线程，查找长任务（>50ms）
│   ├── 表单输入延迟？ --> 检查重渲染、受控组件开销
│   └── 动画卡顿？ --> 检查布局抖动、强制回流
├── 导航后的页面
│   ├── 数据加载？ --> 测量 API 响应时间，检查瀑布式请求
│   └── 客户端渲染？ --> 分析组件渲染时间，检查 N+1 获取
└── 后端 / API
    ├── 单个端点慢？ --> 分析数据库查询，检查索引
    ├── 所有端点慢？ --> 检查连接池、内存、CPU
    └── 间歇性慢？ --> 检查锁竞争、GC 暂停、外部依赖
```

### 步骤 2：识别瓶颈

按类别划分的常见瓶颈：

**前端：**

| 症状 | 可能原因 | 调查方式 |
|---------|-------------|---------------|
| LCP 慢 | 大图片、渲染阻塞资源、服务器慢 | 检查网络瀑布图、图片大小 |
| CLS 高 | 无尺寸的图片、延迟加载的内容、字体偏移 | 检查布局偏移归因 |
| INP 差 | 主线程上的重 JavaScript、大型 DOM 更新 | 检查 Performance 追踪中的长任务 |
| 初始加载慢 | 大包体积、大量网络请求 | 检查包大小、代码分割 |

**后端：**

| 症状 | 可能原因 | 调查方式 |
|---------|-------------|---------------|
| API 响应慢 | N+1 查询、缺少索引、未优化的查询 | 检查数据库查询日志 |
| 内存增长 | 泄漏的引用、无界缓存、大负载 | 堆快照分析 |
| CPU 峰值 | 同步重计算、正则回溯 | CPU 分析 |
| 高延迟 | 缺少缓存、冗余计算、网络跳转 | 通过调用链追踪请求 |

### 步骤 3：修复常见反模式

#### N+1 查询（后端）

```typescript
// 不好：N+1 — 每个任务查询一次 owner
const tasks = await db.tasks.findMany();
for (const task of tasks) {
  task.owner = await db.users.findUnique({ where: { id: task.ownerId } });
}

// 好：带 join/include 的单次查询
const tasks = await db.tasks.findMany({
  include: { owner: true },
});
```

#### 无界数据获取

```typescript
// 不好：获取所有记录
const allTasks = await db.tasks.findMany();

// 好：带限制的分页
const tasks = await db.tasks.findMany({
  take: 20,
  skip: (page - 1) * 20,
  orderBy: { createdAt: 'desc' },
});
```

#### 缺少图片优化（前端）

```html
<!-- 不好：无尺寸、无格式优化 -->
<img src="/hero.jpg" />

<!-- 好：Hero / LCP 图片 — 艺术方向 + 分辨率切换，高优先级 -->
<!--
  两种技术结合：
  - 艺术方向（media）：每个断点不同的裁剪/构图
  - 分辨率切换（srcset + sizes）：每个屏幕密度合适的文件大小
-->
<picture>
  <!-- 移动端：竖向裁剪（8:10） -->
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.avif 400w, /hero-mobile-800.avif 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/avif"
  />
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.webp 400w, /hero-mobile-800.webp 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/webp"
  />
  <!-- 桌面端：横向裁剪（2:1） -->
  <source
    srcset="/hero-800.avif 800w, /hero-1200.avif 1200w, /hero-1600.avif 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/avif"
  />
  <source
    srcset="/hero-800.webp 800w, /hero-1200.webp 1200w, /hero-1600.webp 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/webp"
  />
  <img
    src="/hero-desktop.jpg"
    width="1200"
    height="600"
    fetchpriority="high"
    alt="Hero 图片描述"
  />
</picture>

<!-- 好：首屏以下图片 — 懒加载 + 异步解码 -->
<img
  src="/content.webp"
  width="800"
  height="400"
  loading="lazy"
  decoding="async"
  alt="内容图片描述"
/>
```

#### 不必要的重渲染（React）

```tsx
// 不好：每次渲染创建新对象，导致子组件重渲染
function TaskList() {
  return <TaskFilters options={{ sortBy: 'date', order: 'desc' }} />;
}

// 好：稳定引用
const DEFAULT_OPTIONS = { sortBy: 'date', order: 'desc' } as const;
function TaskList() {
  return <TaskFilters options={DEFAULT_OPTIONS} />;
}

// 对昂贵组件使用 React.memo
const TaskItem = React.memo(function TaskItem({ task }: Props) {
  return <div>{/* 昂贵的渲染 */}</div>;
});

// 对昂贵计算使用 useMemo
function TaskStats({ tasks }: Props) {
  const stats = useMemo(() => calculateStats(tasks), [tasks]);
  return <div>{stats.completed} / {stats.total}</div>;
}
```

#### 大包体积

```typescript
// 现代打包器（Vite、webpack 5+）自动通过 tree-shaking 处理命名导入，
// 前提是依赖提供 ESM 并在 package.json 中标记 `sideEffects: false`。
// 在更改导入风格之前先分析——真正的收益来自分割和懒加载。

// 好：对大型、少用的功能使用动态导入
const ChartLibrary = lazy(() => import('./ChartLibrary'));

// 好：包裹在 Suspense 中的路由级代码分割
const SettingsPage = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <SettingsPage />
    </Suspense>
  );
}
```

#### 缺少缓存（后端）

```typescript
// 缓存频繁读取、很少更改的数据
const CACHE_TTL = 5 * 60 * 1000; // 5 分钟
let cachedConfig: AppConfig | null = null;
let cacheExpiry = 0;

async function getAppConfig(): Promise<AppConfig> {
  if (cachedConfig && Date.now() < cacheExpiry) {
    return cachedConfig;
  }
  cachedConfig = await db.config.findFirst();
  cacheExpiry = Date.now() + CACHE_TTL;
  return cachedConfig;
}

// 静态资源的 HTTP 缓存头部
app.use('/static', express.static('public', {
  maxAge: '1y',           // 缓存 1 年
  immutable: true,        // 永不重新验证（文件名中使用内容哈希）
}));

// API 响应的 Cache-Control
res.set('Cache-Control', 'public, max-age=300'); // 5 分钟
```

## 性能预算

设定预算并强制执行：

```
JavaScript 包：< 200KB gzipped（初始加载）
CSS：< 50KB gzipped
图片：每张 < 200KB（首屏以上）
字体：总计 < 100KB
API 响应时间：< 200ms（p95）
Time to Interactive：< 3.5s（4G 网络）
Lighthouse Performance 分数：≥ 90
```

**在 CI 中强制执行：**
```bash
# 包大小检查
npx bundlesize --config bundlesize.config.json

# Lighthouse CI
npx lhci autorun
```

## 另见

详细的性能检查清单、优化命令和反模式参考，请参见 `references/performance-checklist.md`。


## 常见借口

| 借口 | 现实 |
|---|---|
| "我们稍后优化" | 性能债务会累积。现在修复明显的反模式，推迟微优化。 |
| "在我机器上很快" | 你的机器不是用户的。在代表性硬件和网络上分析。 |
| "这个优化很明显" | 如果你没有测量，你就不知道。先分析。 |
| "用户不会注意到 100ms" | 研究表明 100ms 延迟影响转化率。用户注意到的比你想象的多。 |
| "框架处理了性能" | 框架防止了一些问题，但无法修复 N+1 查询或过大的包。 |

## 危险信号

- 没有分析数据支撑的优化
- 数据获取中的 N+1 查询模式
- 列表端点没有分页
- 图片没有尺寸、懒加载或响应式大小
- 包体积增长未经审查
- 生产环境没有性能监控
- 到处使用 `React.memo` 和 `useMemo`（过度使用和不足使用一样糟糕）

## 验证

任何性能相关更改后：

- [ ] 存在前后测量数据（具体数字）
- [ ] 特定瓶颈已识别并解决
- [ ] Core Web Vitals 在"好"阈值内
- [ ] 包体积没有显著增加
- [ ] 新数据获取代码中无 N+1 查询
- [ ] 性能预算在 CI 中通过（如已配置）
- [ ] 现有测试仍然通过（优化未破坏行为）
