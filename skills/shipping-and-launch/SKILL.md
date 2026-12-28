---
name: shipping-and-launch
description: "準備正式環境上線。準備部署到 production、或被問上線前需要什麼時使用。需要上線前檢查清單、設定監控、規劃分階段 rollout、或需要 rollback 策略時使用。Prepares production launches."
---

# 出貨與上線

## 概觀

有信心地出貨。目標不只是部署——是安全部署，監控就位、rollback 計畫備妥、清楚知道成功長什麼樣。每次上線都應可逆、可觀察、增量。

## 何時使用

- 第一次把功能部署到 production
- 向使用者發佈重大變更
- 遷移資料或基礎設施
- 開 beta 或 early access 計畫
- 任何帶風險的部署（全部都是）

## 上線前檢查清單

### 程式碼品質

- [ ] 所有測試通過（unit、integration、e2e）
- [ ] 建置成功無警告
- [ ] Lint 和型別檢查通過
- [ ] 程式碼已審查核准
- [ ] 沒有上線前應解決的 TODO 註解
- [ ] 正式程式碼沒有 `console.log` 除錯語句
- [ ] 錯誤處理涵蓋預期失敗模式

### 安全

- [ ] 程式碼和版本控制裡沒有秘密
- [ ] 生態系依賴稽核（`npm audit`、`pip-audit`、`cargo audit`……）顯示無 critical 或 high 漏洞
- [ ] 所有面向使用者端點有輸入驗證
- [ ] 認證和授權檢查就位
- [ ] 安全 header 設定（CSP、HSTS 等）
- [ ] 認證端點有速率限制
- [ ] CORS 設定到特定 origin（不是萬用字元）

### 效能

- [ ] Core Web Vitals 在「好」門檻內
- [ ] 關鍵路徑沒有 N+1 查詢
- [ ] 圖片已最佳化（壓縮、響應式大小、lazy loading）
- [ ] Bundle 大小在預算內
- [ ] 資料庫查詢有適當索引
- [ ] 靜態資產和重複查詢有快取設定

### 無障礙

- [ ] 所有互動元素鍵盤可導航
- [ ] 螢幕閱讀器能傳達頁面內容和結構
- [ ] 色彩對比符合 WCAG 2.1 AA（文字 4.5:1）
- [ ] Modal 和動態內容的焦點管理正確
- [ ] 錯誤訊息具描述性且與表單欄位關聯
- [ ] axe-core 或 Lighthouse 沒有無障礙警告

### 基礎設施

- [ ] 環境變數在 production 設定
- [ ] 資料庫遷移已套用（或準備好套用）
- [ ] DNS 和 SSL 設定
- [ ] 靜態資產有 CDN
- [ ] Log 和錯誤回報已設定
- [ ] 健康檢查端點存在且有回應

### 文件

- [ ] README 更新任何新設定需求
- [ ] API 文件是最新的
- [ ] 架構決定有 ADR
- [ ] Changelog 已更新
- [ ] 使用者可見文件已更新（如適用）

## Feature Flag 策略

用 feature flag 把部署和發佈解耦：

```typescript
// Feature flag check
const flags = await getFeatureFlags(userId);

if (flags.taskSharing) {
  // New feature: task sharing
  return <TaskSharingPanel task={task} />;
}

// Default: existing behavior
return null;
```

**Feature flag 生命週期：**

```
1. DEPLOY with flag OFF     → Code is in production but inactive
2. ENABLE for team/beta     → Internal testing in production environment
3. GRADUAL ROLLOUT          → 5% → 25% → 50% → 100% of users
4. MONITOR at each stage    → Watch error rates, performance, user feedback
5. CLEAN UP                 → Remove flag and dead code path after full rollout
```

**規則：**
- 每個 feature flag 有負責人和到期日
- 完全 rollout 後兩週內清理 flag
- 不巢狀 feature flag（製造指數組合）
- CI 測試 flag on 和 off 兩種狀態

## 分階段 Rollout

### Rollout 序列

```
1. DEPLOY to staging
   └── Full test suite in staging environment
   └── Manual smoke test of critical flows

2. DEPLOY to production (feature flag OFF)
   └── Verify deployment succeeded (health check)
   └── Check error monitoring (no new errors)

3. ENABLE for team (flag ON for internal users)
   └── Team uses the feature in production
   └── 24-hour monitoring window

4. CANARY rollout (flag ON for 5% of users)
   └── Monitor error rates, latency, user behavior
   └── Compare metrics: canary vs. baseline
   └── 24-48 hour monitoring window
   └── Advance only if all thresholds pass (see table below)

5. GRADUAL increase (25% -> 50% -> 100%)
   └── Same monitoring at each step
   └── Ability to roll back to previous percentage at any point

6. FULL rollout (flag ON for all users)
   └── Monitor for 1 week
   └── Clean up feature flag
```

### Rollout 決策門檻

用這些門檻在每個階段決定前進、停住或回滾：

| 指標 | 前進（綠） | 停住調查（黃） | 回滾（紅） |
|------|-----------|---------------|-----------|
| 錯誤率 | 在基線 10% 內 | 高於基線 10–100% | >2 倍基線 |
| P95 延遲 | 在基線 20% 內 | 高於基線 20–50% | >50% 高於基線 |
| 客戶端 JS 錯誤 | 無新錯誤類型 | 新錯誤 <0.1% session | 新錯誤 >0.1% session |
| 商業指標 | 中性或正向 | 下降 <5%（可能是雜訊） | 下降 >5% |

### 何時回滾

立即回滾如果：
- 錯誤率增加超過 2 倍基線
- P95 延遲增加超過 50%
- 使用者回報問題尖峰
- 偵測到資料完整性問題
- 發現安全漏洞

## 監控與可觀察性

### 監控什麼

```
Application metrics:
├── Error rate (total and by endpoint)
├── Response time (p50, p95, p99)
├── Request volume
├── Active users
└── Key business metrics (conversion, engagement)

Infrastructure metrics:
├── CPU and memory utilization
├── Database connection pool usage
├── Disk space
├── Network latency
└── Queue depth (if applicable)

Client metrics:
├── Core Web Vitals (LCP, INP, CLS)
├── JavaScript errors
├── API error rates from client perspective
└── Page load time
```

### 錯誤回報

```typescript
// Set up error boundary with reporting
class ErrorBoundary extends React.Component<React.PropsWithChildren> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // Report to error tracking service
    reportError(error, {
      componentStack: info.componentStack,
      userId: getCurrentUser()?.id,
      page: window.location.pathname,
    });
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback onRetry={() => this.setState({ hasError: false })} />;
    }
    return this.props.children;
  }
}

// Server-side error reporting
app.use((err: Error & { status?: number }, req: Request, res: Response, next: NextFunction) => {
  if (err.status && err.status >= 400 && err.status < 500) return res.status(err.status).json({ error: { code: 'CLIENT_ERROR', message: err.message } });

  reportError(err, {
    method: req.method,
    url: req.url,
    userId: req.user?.id,
  });

  // Don't expose internals to users
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' },
  });
});
```

### 上線後驗證

上線後第一小時：

```
1. Check health endpoint returns 200
2. Check error monitoring dashboard (no new error types)
3. Check latency dashboard (no regression)
4. Test the critical user flow manually
5. Verify logs are flowing and readable
6. Confirm rollback mechanism works (dry run if possible)
```

## 錯誤預算 Release 閘門

服務的錯誤預算——你的 SLO 允許失敗的請求或時間比例——決定上線安不安全。把它當客觀閘門——不是談判：

```
預算剩餘 > 20%  →  正常出貨；密切監控
預算剩餘 0–20%  →  只緩慢 rollout；無高風險變更
預算耗盡        →  凍結功能工作；全力可靠性
預算重置        →  恢復正常步調；把恢復的修復烤進去
```

Canary 期間的高 burn rate（比基線步調更快消耗預算）是上表 rollout 門檻的**停住**訊號——當錯誤率升高同等處理。

## 回滾策略

每次部署在發生前都需要回滾計畫：

```markdown
## Rollback Plan for [Feature/Release]

### Trigger Conditions
- Error rate > 2x baseline
- P95 latency > [X]ms
- User reports of [specific issue]

### Rollback Steps
1. Disable feature flag (if applicable)
   OR
1. Deploy previous version: `git revert <commit> && git push`
2. Verify rollback: health check, error monitoring
3. Communicate: notify team of rollback

### Database Considerations
- Migration [X] has a rollback: <verified command or runbook link>
- Data inserted by new feature: [preserved / cleaned up]

### Time to Rollback
- Feature flag: < 1 minute
- Redeploy previous version: < 5 minutes
- Database rollback: < 15 minutes
```

## 另見

- 每個變更在此清單前都要過的專案級 Definition of Done，見上游 `references/shared/definition-of-done.md`
- 安全上線前檢查，見上游 `references/shared/security-checklist.md`
- 效能上線前檢查清單，見上游 `references/shared/performance-checklist.md`
- 上線前無障礙驗證，見上游 `references/shared/accessibility-checklist.md`
- 告警規則和 SLO 連動門檻，見 `observability-and-instrumentation`

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「staging 能用，production 就能用」 | Production 有不同的資料、流量模式和邊界案例。部署後監控。 |
| 「這個不需要 feature flag」 | 每個功能都受益於 kill switch。即使「簡單」變更也能弄壞東西。 |
| 「監控是開銷」 | 沒監控意味著你從使用者抱怨而不是 dashboard 發現問題。 |
| 「之後再加監控」 | 上線前加。你看不到的東西無法除錯。 |
| 「回滾是承認失敗」 | 回滾是負責任的工程。出貨壞掉的功能才是失敗。 |
| 「錯誤率看起來沒事，繼續出」 | 查 burn rate，不只是當前錯誤率。比基線快消耗預算是停住訊號，即使個別門檻全綠。 |

## 警訊

- 沒有回滾計畫就部署
- Production 沒監控或錯誤回報
- Big-bang release（一次全上，沒有 staging）
- 沒有到期日或負責人的 feature flag
- 上線後第一小時沒人監控
- Production 環境設定靠記憶，不是程式碼
- 「週五下午了，上吧」
- 錯誤預算耗盡但功能工作照舊繼續

## 驗證

部署前：

- [ ] 上線前檢查清單完成（所有區段綠燈）
- [ ] Feature flag 已設定（如適用）
- [ ] 回滾計畫已文件化
- [ ] 監控 dashboard 已設
- [ ] 團隊已通知部署

部署後：

- [ ] 健康檢查回 200
- [ ] 錯誤率正常
- [ ] 延遲正常
- [ ] 關鍵使用者流程可用
- [ ] Log 在流動
- [ ] 回滾已測試或驗證就緒

每個出貨的服務：

- [ ] 錯誤預算政策就位：知道預算低於 20% 和耗盡時要採取什麼行動

> 改編自 addyosmani/agent-skills 的 shipping-and-launch skill（MIT License）。
