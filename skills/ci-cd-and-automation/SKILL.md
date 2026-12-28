---
name: ci-cd-and-automation
description: "自動化 CI/CD pipeline 設定。設定或修改建置和部署 pipeline 時使用。需要自動化品質閘門、在 CI 配置測試 runner、或建立部署策略時使用。Automates CI/CD pipeline setup."
---

# CI/CD 與自動化

## 概觀

自動化品質閘門，讓沒有變更在沒過測試、lint、型別檢查和建置前到達 production。CI/CD 是其他所有 skill 的執行機制——它抓人類和 agent 漏掉的，而且在每個變更上一致地做。

**Shift Left：** 盡早在 pipeline 抓到問題。Lint 階段抓到的 bug 花幾分鐘；同一個 bug 抓到 production 花幾小時。把檢查往上游移——靜態分析在測試前、測試在 staging 前、staging 在 production 前。

**更快更安全：** 更小批次和更頻繁發佈降低風險，不是增加。含 3 個變更的部署比含 30 個的好除錯。頻繁發佈建立對發佈流程本身的信心。

## 何時使用

- 設定新專案的 CI pipeline
- 加或改自動化檢查
- 配置部署 pipeline
- 變更應觸發自動化驗證時
- 除錯 CI 失敗

## 品質閘門 Pipeline

每個變更在 merge 前過這些閘門：

```
Pull Request Opened
    │
    ▼
┌─────────────────┐
│   LINT CHECK     │  eslint, prettier
│   ↓ pass         │
│   TYPE CHECK     │  tsc --noEmit
│   ↓ pass         │
│   UNIT TESTS     │  jest/vitest
│   ↓ pass         │
│   BUILD          │  npm run build
│   ↓ pass         │
│   INTEGRATION    │  API/DB tests
│   ↓ pass         │
│   E2E (optional) │  Playwright/Cypress
│   ↓ pass         │
│   SECURITY AUDIT │  npm audit
│   ↓ pass         │
│   BUNDLE SIZE    │  bundlesize check
└─────────────────┘
    │
    ▼
  Ready for review
```

**沒有閘門可跳。** Lint 失敗就修 lint——不要關規則。測試失敗就修程式碼——不要跳測試。

## GitHub Actions 設定

### 基本 CI Pipeline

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
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npx tsc --noEmit

      - name: Test
        run: npm test -- --coverage

      - name: Build
        run: npm run build

      - name: Security audit
        run: npm audit --audit-level=high
```

### 帶資料庫整合測試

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
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Run migrations
        run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
      - name: Integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
```

> **注意：** 即使是 CI 專用測試資料庫，憑證也用 GitHub Secrets 而不是硬編碼。這建立好習慣，防止測試憑證在其他上下文意外重用。

### E2E 測試

```yaml
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Install Playwright
        run: npx playwright install --with-deps chromium
      - name: Build
        run: npm run build
      - name: Run E2E tests
        run: npx playwright test
      - uses: actions/upload-artifact@v6
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

## 把 CI 失敗回餵給 Agent

AI agent 配 CI 的威力在回饋迴圈。CI 失敗時：

```
CI fails
    │
    ▼
Copy the failure output
    │
    ▼
Feed it to the agent:
"The CI pipeline failed with this error:
[paste specific error]
Fix the issue and verify locally before pushing again."
    │
    ▼
Agent fixes → pushes → CI runs again
```

**關鍵模式：**

```
Lint failure → Agent runs `npm run lint -- --fix` and commits
Type error  → Agent reads the error location and fixes the type
Test failure → Agent follows debugging-and-error-recovery skill
Build error → Agent checks config and dependencies
```

## 部署策略

### Preview 部署

每個 PR 拿 preview 部署做手動測試：

```yaml
# Deploy preview on PR (Vercel/Netlify/etc.)
deploy-preview:
  runs-on: ubuntu-latest
  if: github.event_name == 'pull_request'
  steps:
    - uses: actions/checkout@v6
    - name: Deploy preview
      run: npx vercel --token=${{ secrets.VERCEL_TOKEN }}
```

### Feature Flag

Feature flag 把部署和發佈解耦。把不完整或高風險功能部署在 flag 後面，讓你能：

- **出貨程式碼但不啟用。** 提早 merge 到 main，準備好再啟用。
- **不重新部署就回滾。** 關 flag 而不是 revert 程式碼。
- **Canary 新功能。** 先開 1% 使用者，再 10%，再 100%。
- **跑 A/B 測試。** 比較有無功能的行為。

```typescript
// Simple feature flag pattern
if (featureFlags.isEnabled('new-checkout-flow', { userId })) {
  return renderNewCheckout();
}
return renderLegacyCheckout();
```

**Flag 生命週期：** 建立 → 開啟測試 → Canary → 完全 rollout → 移除 flag 和死程式碼路徑。永遠活著的 flag 變技術債——建立時設清理日期。

### 分階段 Rollout

```
PR merged to main
    │
    ▼
  Staging deployment (auto)
    │ Manual verification
    ▼
  Production deployment (manual trigger or auto after staging)
    │
    ▼
  Monitor for errors (15-minute window)
    │
    ├── Errors detected → Rollback
    └── Clean → Done
```

### 回滾計畫

每次部署應可逆：

```yaml
# Manual rollback workflow
name: Rollback
on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to rollback to'
        required: true

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      - name: Rollback deployment
        env:
          VERSION: ${{ inputs.version }}
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
        run: |
          # Deploy the specified previous version. Pass the input through env,
          # never interpolate it into the script (shell injection). The runner
          # has no Vercel login, so the CLI needs the token explicitly.
          npx vercel rollback "$VERSION" --token "$VERCEL_TOKEN" --yes
```

## 環境管理

```
.env.example       → Committed (template for developers)
.env                → NOT committed (local development)
.env.test           → Committed (test environment, no real secrets)
CI secrets          → Stored in GitHub Secrets / vault
Production secrets  → Stored in deployment platform / vault
```

CI 永遠不該有 production 秘密。CI 測試用獨立秘密。

新 worktree 或 CI checkout 會省略 gitignored 的 fixtures（`.env`、seed 資料、產生的 demo 內容）。品質閘門跑之前明確佈建它們，否則閘門驗證的是你以為不同的環境。

## CI 之外的自動化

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

### Build Cop 角色

指定一個負責保持 CI 綠燈的人。建置壞掉時，Build Cop 的工作是修或 revert——不是讓變更弄壞它的人。這防止壞掉的建置累積，因為每個人都以為別人會修。

### PR 檢查

- **必需審查：** merge 前至少 1 個核准
- **必需狀態檢查：** CI 必須過才能 merge
- **分支保護：** main 不准 force-push
- **Auto-merge：** 所有檢查過且核准，自動 merge

## CI 最佳化

Pipeline 超過 10 分鐘時，按影響排序套用這些策略：

```
CI pipeline 慢？
├── 快取依賴
│   └── 用 setup-node 的 cache 選項（或 actions/cache）快取套件管理器，不是 node_modules
├── 平行跑 jobs
│   └── 把 lint、typecheck、test、build 拆成獨立平行 jobs
├── 只跑變更的
│   └── 用 path filter 跳過無關 jobs（如 docs-only PR 跳過 e2e）
├── 用 matrix builds
│   └── 把測試套件分片到多個 runners
├── 最佳化測試套件
│   └── 把慢測試移出關鍵路徑，改排程跑
└── 用更大 runners
    └── GitHub-hosted 更大 runners 或 CPU 重度建置用 self-hosted
```

**範例：快取和平行**
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npx tsc --noEmit

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm test -- --coverage
```

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「CI 太慢」 | 最佳化 pipeline（見上 CI 最佳化），不要跳過。5 分鐘 pipeline 防數小時除錯。 |
| 「這變更很小，跳過 CI」 | 小變更也弄壞建置。CI 對小變更本來就快。 |
| 「測試 flaky，重跑就好」 | Flaky 測試遮真 bug 且浪費所有人時間。修 flaky。 |
| 「之後再加 CI」 | 沒 CI 的專案累積壞狀態。第一天就設好。 |
| 「手動測試就夠」 | 手動測試不 scale 也不可重現。能自動化的就自動化。 |

## 警訊

- 專案沒有 CI pipeline
- CI 失敗被忽略或靜音
- 為了讓 pipeline 過而在 CI 停用測試
- 沒有 staging 驗證就部署 production
- 沒有回滾機制
- 秘密存程式碼或 CI 設定檔（不是 secrets manager）
- CI 時間很長且沒有最佳化努力

## 驗證

設好或修改 CI 後：

- [ ] 所有品質閘門都在（lint、types、tests、build、audit）
- [ ] Pipeline 在每個 PR 和 main push 跑
- [ ] 失敗擋 merge（分支保護已設）
- [ ] CI 結果回餵開發迴圈
- [ ] 秘密存 secrets manager，不是程式碼
- [ ] 部署有回滾機制
- [ ] 測試套件 pipeline 跑在 10 分鐘內

> 改編自 addyosmani/agent-skills 的 ci-cd-and-automation skill（MIT License）。配套模板見上游 GitHub Actions 範例。
