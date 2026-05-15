---
name: ci-cd-and-automation
description: 自动化 CI/CD 流水线设置。在设置或修改构建和部署流水线时使用。当需要自动化质量门禁、在 CI 中配置测试运行器或建立部署策略时使用。
---

# CI/CD 与自动化

## 概述

自动化质量门禁，确保没有任何变更能在未通过测试、lint、类型检查和构建的情况下到达生产环境。CI/CD 是所有其他技能的执行机制——它捕获人类和代理遗漏的问题，并在每次变更时一致地执行。

**左移：** 尽早在流水线中捕获问题。在 lint 阶段捕获的缺陷只需几分钟；在生产环境中捕获的同一缺陷需要数小时。将检查向上游移动——静态分析先于测试，测试先于预发布，预发布先于生产。

**越快越安全：** 更小的批次和更频繁的发布降低风险，而非增加风险。包含 3 个变更的部署比包含 30 个的更容易调试。频繁发布建立对发布流程本身的信心。

## 何时使用

- 设置新项目的 CI 流水线
- 添加或修改自动化检查
- 配置部署流水线
- 当变更应触发自动化验证时
- 调试 CI 失败

## 质量门禁流水线

每个变更在合并前经过这些门禁：

```
Pull Request 已创建
    │
    ▼
┌─────────────────┐
│   LINT 检查      │  eslint, prettier
│   ↓ 通过         │
│   类型检查       │  tsc --noEmit
│   ↓ 通过         │
│   单元测试       │  jest/vitest
│   ↓ 通过         │
│   构建           │  npm run build
│   ↓ 通过         │
│   集成测试       │  API/DB 测试
│   ↓ 通过         │
│   E2E（可选）    │  Playwright/Cypress
│   ↓ 通过         │
│   安全审计       │  npm audit
│   ↓ 通过         │
│   包大小检查     │  bundlesize check
└─────────────────┘
    │
    ▼
  准备审查
```

**任何门禁都不能跳过。** 如果 lint 失败，修复 lint——不要禁用规则。如果测试失败，修复代码——不要跳过测试。

## GitHub Actions 配置

### 基本 CI 流水线

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: 安装依赖
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: 类型检查
        run: npx tsc --noEmit

      - name: 测试
        run: npm test -- --coverage

      - name: 构建
        run: npm run build

      - name: 安全审计
        run: npm audit --audit-level=high
```

### 带数据库集成测试

```yaml
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: ci_user
          POSTGRES_PASSWORD: ${{ secrets.CI_DB_PASSWORD }}
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: 运行迁移
        run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
      - name: 集成测试
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
```

> **注意：** 即使是仅用于 CI 的测试数据库，也应使用 GitHub Secrets 管理凭据，而非硬编码值。这能培养良好习惯，防止测试凭据在其他场景中被意外复用。

### E2E 测试

```yaml
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: 安装 Playwright
        run: npx playwright install --with-deps chromium
      - name: 构建
        run: npm run build
      - name: 运行 E2E 测试
        run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

## 将 CI 失败反馈给代理

CI 与 AI 代理的威力在于反馈循环。当 CI 失败时：

```
CI 失败
    │
    ▼
复制失败输出
    │
    ▼
将其提供给代理：
"CI 流水线失败，错误如下：
[粘贴具体错误]
修复问题并在本地验证后再推送。"
    │
    ▼
代理修复 → 推送 → CI 再次运行
```

**关键模式：**

```
Lint 失败  → 代理运行 `npm run lint --fix` 并提交
类型错误  → 代理读取错误位置并修复类型
测试失败  → 代理遵循 debugging-and-error-recovery 技能
构建错误  → 代理检查配置和依赖
```

## 部署策略

### 预览部署

每个 PR 获得一个预览部署用于手动测试：

```yaml
# 在 PR 时部署预览 (Vercel/Netlify 等)
deploy-preview:
  runs-on: ubuntu-latest
  if: github.event_name == 'pull_request'
  steps:
    - uses: actions/checkout@v4
    - name: 部署预览
      run: npx vercel --token=${{ secrets.VERCEL_TOKEN }}
```

### 功能开关

功能开关将部署与发布解耦。将未完成或有风险的功能通过开关部署，这样你可以：

- **部署代码但不启用。** 尽早合并到 main，准备好时再启用。
- **无需重新部署即可回退。** 禁用开关而非回退代码。
- **灰度新功能。** 先对 1% 用户启用，然后 10%，然后 100%。
- **运行 A/B 测试。** 比较有无功能时的行为差异。

```typescript
// 简单的功能开关模式
if (featureFlags.isEnabled('new-checkout-flow', { userId })) {
  return renderNewCheckout();
}
return renderLegacyCheckout();
```

**开关生命周期：** 创建 → 为测试启用 → 灰度 → 全面推出 → 移除开关和死代码。永远存在的开关会变成技术债——创建时就设定清理日期。

### 分阶段发布

```
PR 合并到 main
    │
    ▼
  预发布部署（自动）
    │ 手动验证
    ▼
  生产部署（手动触发或预发布后自动）
    │
    ▼
  监控错误（15 分钟窗口）
    │
    ├── 检测到错误 → 回退
    └── 正常 → 完成
```

### 回退计划

每次部署都应该是可逆的：

```yaml
# 手动回退工作流
name: Rollback
on:
  workflow_dispatch:
    inputs:
      version:
        description: '要回退到的版本'
        required: true

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      - name: 回退部署
        run: |
          # 部署指定的先前版本
          npx vercel rollback ${{ inputs.version }}
```

## 环境管理

```
.env.example       → 已提交（开发者模板）
.env                → 未提交（本地开发）
.env.test           → 已提交（测试环境，无真实密钥）
CI 密钥             → 存储在 GitHub Secrets / vault
生产密钥            → 存储在部署平台 / vault
```

CI 不应有生产密钥。使用单独的密钥用于 CI 测试。

## CI 之外的自动化

### Dependabot / Renovate

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 5
```

### 构建值班角色

指定负责保持 CI 绿灯的人。当构建中断时，构建值班的工作是修复或回退——而不是导致中断的人。这防止了每个人都以为别人会修复而积累中断构建。

### PR 检查

- **必需审查：** 合并前至少 1 个批准
- **必需状态检查：** 合并前 CI 必须通过
- **分支保护：** 禁止强制推送到 main
- **自动合并：** 如果所有检查通过且已批准，自动合并

## CI 优化

当流水线超过 10 分钟时，按影响顺序应用以下策略：

```
CI 流水线慢？
├── 缓存依赖
│   └── 使用 actions/cache 或 setup-node 的 cache 选项缓存 node_modules
├── 并行运行任务
│   └── 将 lint、类型检查、测试、构建拆分为独立的并行任务
├── 只运行变更的部分
│   └── 使用路径过滤跳过不相关的任务（例如，仅文档 PR 跳过 e2e）
├── 使用矩阵构建
│   └── 在多个运行器上分片测试套件
├── 优化测试套件
│   └── 将慢测试从关键路径移除，改为定时运行
└── 使用更大的运行器
    └── GitHub 托管的更大运行器或自托管用于 CPU 密集型构建
```

**示例：缓存和并行**
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npx tsc --noEmit

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm test -- --coverage
```

## 常见自我辩解

| 自我辩解 | 现实 |
|---|---|
| "CI 太慢了" | 优化流水线（参见 CI 优化），不要跳过。5 分钟的流水线能防止数小时的调试。 |
| "这个变更很简单，跳过 CI" | 简单的变更也会破坏构建。CI 对简单变更运行本来就很快。 |
| "测试不稳定，重新运行就好" | 不稳定的测试掩盖真实缺陷，浪费所有人的时间。修复不稳定性。 |
| "之后再加 CI" | 没有 CI 的项目会积累损坏状态。第一天就设置。 |
| "手动测试就够了" | 手动测试不可扩展且不可重复。尽可能自动化。 |

## 危险信号

- 项目中没有 CI 流水线
- CI 失败被忽略或静默
- 在 CI 中禁用测试以使流水线通过
- 生产部署没有预发布验证
- 没有回退机制
- 密钥存储在代码或 CI 配置文件中（而非密钥管理器）
- CI 时间长但没有优化努力

## 验证

设置或修改 CI 后：

- [ ] 所有质量门禁都存在（lint、类型、测试、构建、审计）
- [ ] 流水线在每个 PR 和推送到 main 时运行
- [ ] 失败阻止合并（已配置分支保护）
- [ ] CI 结果反馈到开发循环
- [ ] 密钥存储在密钥管理器中，而非代码中
- [ ] 部署有回退机制
- [ ] 流水线测试套件运行时间在 10 分钟以内
