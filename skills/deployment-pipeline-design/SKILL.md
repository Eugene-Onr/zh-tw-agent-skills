---
name: deployment-pipeline-design
description: "設計多階段 CI/CD pipeline，包含核准閘門、安全檢查和部署編排。在設計零停機部署 pipeline、實作 canary rollout 策略、設定多環境晉升流程、或除錯 CI/CD 中失敗的部署閘門時使用。Design multi-stage CI/CD pipelines with approval gates, security checks, and deployment orchestration."
---

# 部署 Pipeline 設計

多階段 CI/CD pipeline 的架構模式，包含核准閘門、部署策略和環境晉升流程。

## 目的

設計穩健、安全的部署 pipeline，透過正確的階段組織、自動化品質閘門和漸進式交付策略，在速度與安全之間取得平衡。

## 輸入 / 輸出

### 你提供什麼

- **應用程式類型**：語言/runtime、容器化或裸機、單體或微服務
- **部署目標**：Kubernetes、ECS、VM、serverless 或 PaaS
- **環境拓樸**：環境數量（dev/staging/prod）、區域配置、air-gap 需求
- **Rollout 需求**：可接受停機、回滾 SLA、流量切分需求、canary vs blue-green 偏好
- **閘門限制**：核准團隊、必要測試覆蓋率門檻、合規掃描（SAST、DAST、SCA）
- **監控棧**：Prometheus、Datadog、CloudWatch 或用於自動晉升決策的其他指標來源

### 這個 skill 產出什麼

- **Pipeline 設定**：階段定義、job 相依、平行度和快取策略
- **部署策略**：選定的 rollout 模式加註解設定（canary 權重、blue-green 切換、rolling 參數）
- **健康檢查設定**：shallow vs deep readiness probe、部署後 smoke test 腳本
- **閘門定義**：自動化指標門檻和手動核准流程
- **回滾計畫**：自動回滾觸發和手動 runbook 步驟

## 何時使用

- 為新服務或平台遷移設計 CI/CD 架構
- 在環境之間實作部署閘門
- 設定帶強制安全掃描的多環境 pipeline
- 建立 canary 或 blue-green 的漸進式交付
- 除錯「階段都成功但正式環境行為錯誤」的 pipeline
- 透過指標退化時自動回滾降低 MTTR

## Pipeline 階段

### 標準 Pipeline 流程

```
┌─────────┐   ┌──────┐   ┌─────────┐   ┌────────┐   ┌──────────┐
│  Build  │ → │ Test │ → │ Staging │ → │ Approve│ → │Production│
└─────────┘   └──────┘   └─────────┘   └────────┘   └──────────┘
```

### 詳細階段拆解

1. **Source**——程式碼 checkout、相依圖解析
2. **Build**——編譯、打包、容器化、簽署產物
3. **Test**——單元、整合、SAST/SCA 安全掃描
4. **Staging Deploy**——部署到 staging 環境加 smoke test
5. **Integration Tests**——E2E、contract test、效能基準
6. **Approval Gate**——手動或自動化指標閘門
7. **Production Deploy**——canary、blue-green 或 rolling 策略
8. **Verification**——deep health check、synthetic monitoring
9. **Rollback**——失敗訊號時自動回滾

## 核准閘門模式

### 模式一：手動核准（GitHub Actions）

```yaml
production-deploy:
  needs: staging-deploy
  environment:
    name: production
    url: https://app.example.com
  runs-on: ubuntu-latest
  steps:
    - name: Deploy to production
      run: kubectl apply -f k8s/production/
```

GitHub 的環境保護規則在這個 job 開始前強制要求審核者。
在 **Settings → Environments → production → Required reviewers** 設定。

### 模式二：時間延遲核准（GitLab CI）

```yaml
deploy:production:
  stage: deploy
  script:
    - deploy.sh production
  environment:
    name: production
  when: delayed
  start_in: 30 minutes
  only:
    - main
```

### 模式三：多重核准（Azure Pipelines）

```yaml
stages:
  - stage: Production
    dependsOn: Staging
    jobs:
      - deployment: Deploy
        environment:
          name: production
        strategy:
          runOnce:
            preDeploy:
              steps:
                - task: ManualValidation@0
                  inputs:
                    notifyUsers: "team-leads@example.com"
                    instructions: "Review staging metrics before approving"
```

### 模式四：自動化指標閘門

用 AnalysisTemplate（Argo Rollouts）或自訂閘門腳本，在錯誤率超過門檻時阻擋晉升：

```yaml
# Argo Rollouts AnalysisTemplate——自動阻擋 canary 晉升
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
  - name: success-rate
    interval: 60s
    successCondition: "result[0] >= 0.95"
    failureCondition: "result[0] < 0.90"
    inconclusiveLimit: 3
    provider:
      prometheus:
        address: http://prometheus:9090
        query: |
          sum(rate(http_requests_total{status!~"5..",job="my-app"}[2m]))
          / sum(rate(http_requests_total{job="my-app"}[2m]))
```

## 部署策略

### 決策表

| 策略 | 停機 | 回滾速度 | 成本影響 | 最適合 |
|------|------|----------|----------|--------|
| Rolling | 無 | ~分鐘 | 無 | 大多數無狀態服務 |
| Blue-Green | 無 | 即時 | 2x 基礎設施（暫時） | 高風險或資料庫遷移 |
| Canary | 無 | 即時 | 最小 | 高流量、指標驅動 |
| Recreate | 有 | 快 | 無 | dev/test、批次工作 |
| Feature Flag | 無 | 即時 | 無 | 漸進式功能曝光 |

### 1. Rolling 部署

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2         # rollout 期間最多 12 個 pod
      maxUnavailable: 1   # 永遠至少 9 個 pod 在服務
```

特性：漸進 rollout、零停機、容易回滾，適合大多數應用程式。

### 2. Blue-Green 部署

```bash
# 把流量從 blue 切到 green
kubectl apply -f k8s/green-deployment.yaml
kubectl rollout status deployment/my-app-green

# 翻轉 service selector
kubectl patch service my-app -p '{"spec":{"selector":{"version":"green"}}}'

# 需要時即時回滾
kubectl patch service my-app -p '{"spec":{"selector":{"version":"blue"}}}'
```

特性：即時切換、容易回滾、暫時雙倍基礎設施成本，適合高風險、
預熱時間長的部署。

### 3. Canary 部署（Argo Rollouts）

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-app
spec:
  replicas: 10
  strategy:
    canary:
      analysis:
        templates:
          - templateName: success-rate
        startingStep: 2
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - setWeight: 25
        - pause: { duration: 5m }
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100
```

特性：漸進流量轉移、真實使用者指標驗證、自動晉升或回滾，
需要 Argo Rollouts 或 service mesh。

### 4. Feature Flags

```python
from flagsmith import Flagsmith

flagsmith = Flagsmith(environment_key="API_KEY")

if flagsmith.has_feature("new_checkout_flow"):
    process_checkout_v2()
else:
    process_checkout_v1()
```

特性：部署但不發佈、A/B 測試、按使用者群組即時回滾，
細粒度控制獨立於部署。

## Pipeline 編排

### 多階段 Pipeline 範例（GitHub Actions）

```yaml
name: Production Pipeline

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.build.outputs.image }}
    steps:
      - uses: actions/checkout@v4
      - name: Build and push Docker image
        id: build
        run: |
          IMAGE=myapp:${{ github.sha }}
          docker build -t $IMAGE .
          docker push $IMAGE
          echo "image=$IMAGE" >> $GITHUB_OUTPUT

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Unit tests
        run: make test
      - name: Security scan
        run: trivy image ${{ needs.build.outputs.image }}

  deploy-staging:
    needs: test
    environment:
      name: staging
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: kubectl apply -f k8s/staging/

  integration-test:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - name: Run E2E tests
        run: npm run test:e2e

  deploy-production:
    needs: integration-test
    environment:
      name: production        # 卡在這裡直到核准者批准
    runs-on: ubuntu-latest
    steps:
      - name: Canary deployment
        run: |
          kubectl apply -f k8s/production/
          kubectl argo rollouts promote my-app

  verify:
    needs: deploy-production
    runs-on: ubuntu-latest
    steps:
      - name: Deep health check
        run: |
          for i in {1..12}; do
            STATUS=$(curl -sf https://app.example.com/health/ready | jq -r '.status')
            [ "$STATUS" = "ok" ] && exit 0
            sleep 10
          done
          exit 1
      - name: Notify on success
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d '{"text":"Production deployment successful: ${{ github.sha }}"}'
```

## 健康檢查

### Shallow vs Deep 健康端點

shallow `/ping` 在下游依賴壞掉時也回 200。在晉升流量前，用會驗證實際依賴的 deep readiness 端點：

```python
# /health/ready——查真實依賴，pipeline 閘門用這個
@app.get("/health/ready")
async def readiness():
    checks = {
        "database": await check_db_connection(),
        "cache":    await check_redis_connection(),
        "queue":    await check_queue_connection(),
    }
    status = "ok" if all(checks.values()) else "degraded"
    code = 200 if status == "ok" else 503
    return JSONResponse({"status": status, "checks": checks}, status_code=code)
```

### 部署後驗證腳本

```bash
#!/usr/bin/env bash
# verify-deployment.sh——每次正式部署後跑
set -euo pipefail

ENDPOINT="${1:?usage: verify-deployment.sh <base-url>}"
MAX_ATTEMPTS=12
SLEEP_SECONDS=10

for i in $(seq 1 $MAX_ATTEMPTS); do
  STATUS=$(curl -sf "$ENDPOINT/health/ready" | jq -r '.status' 2>/dev/null || echo "unreachable")
  if [ "$STATUS" = "ok" ]; then
    echo "Health check passed after $((i * SLEEP_SECONDS))s"
    exit 0
  fi
  echo "Attempt $i/$MAX_ATTEMPTS: status=$STATUS — retrying in ${SLEEP_SECONDS}s"
  sleep "$SLEEP_SECONDS"
done

echo "Health check failed after $((MAX_ATTEMPTS * SLEEP_SECONDS))s"
exit 1
```

## 回滾策略

### Pipeline 內自動回滾

```yaml
deploy-and-verify:
  steps:
    - name: Deploy new version
      run: kubectl apply -f k8s/

    - name: Wait for rollout
      run: kubectl rollout status deployment/my-app --timeout=5m

    - name: Post-deployment health check
      id: health
      run: ./scripts/verify-deployment.sh https://app.example.com

    - name: Rollback on failure
      if: failure()
      run: |
        kubectl rollout undo deployment/my-app
        echo "Rolled back to previous revision"
```

### 手動回滾指令

```bash
# 列出 revision 歷史（含 change-cause）
kubectl rollout history deployment/my-app

# 回滾到前一版
kubectl rollout undo deployment/my-app

# 回滾到指定 revision
kubectl rollout undo deployment/my-app --to-revision=3

# 驗證回滾完成
kubectl rollout status deployment/my-app
```

進階回滾策略（含資料庫遷移回滾、Argo Rollouts abort 流程）見上游
`references/advanced-strategies.md`。

## 監控與指標

### 要追蹤的關鍵 DORA 指標

| 指標 | 精英目標 | 怎麼量 |
|------|----------|--------|
| 部署頻率 | 每天多次 | 每日 pipeline 執行次數 |
| 變更前置時間 | < 1 小時 | commit 時間戳 → 正式部署 |
| 變更失敗率 | < 5% | 失敗部署 / 總部署 |
| 平均恢復時間 | < 1 小時 | 事件開啟 → 服務恢復 |

### 部署後指標驗證

```yaml
- name: Verify error rate post-deployment
  run: |
    sleep 60  # 讓指標累積

    ERROR_RATE=$(curl -sf "$PROMETHEUS_URL/api/v1/query" \
      --data-urlencode 'query=sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))' \
      | jq '.data.result[0].value[1]')

    echo "Current error rate: $ERROR_RATE"
    if (( $(echo "$ERROR_RATE > 0.01" | bc -l) )); then
      echo "Error rate $ERROR_RATE exceeds 1% threshold — triggering rollback"
      exit 1
    fi
```

## 疑難排解

### Pipeline 健康檢查過了，但正式環境服務不健康

Pipeline 健康檢查打的是 shallow `/ping` 端點，下游資料庫不可達時也回 200。用會驗證實際依賴的 deep readiness check（見上方健康檢查章節）。

### Canary 部署永遠晉升不到 100%

Argo Rollouts 需要有效的 `AnalysisTemplate` 才會自動晉升。如果 Prometheus 查詢沒有資料（例如指標名改了），analysis 停在 inconclusive、晉升卡住。加 `inconclusiveLimit` 讓 rollout 快速失敗而不是無限等：

```yaml
spec:
  metrics:
  - name: error-rate
    failureCondition: "result[0] > 0.05"
    inconclusiveLimit: 2   # 2 次 inconclusive 後失敗，不要無限掛著
    provider:
      prometheus:
        query: |
          sum(rate(http_requests_total{status=~"5.."}[2m]))
          / sum(rate(http_requests_total[2m]))
```

### Staging 部署成功但 production job 永遠不開始

檢查 production 環境保護規則有沒有設——缺 reviewer 指派會讓核准閘門無限等待且沒有通知。GitHub Actions 裡，確保在 **Settings → Environments → production** 設了存在的使用者或團隊為 **Required reviewers**。

### Docker layer cache 每次都失效導致建置慢

如果 `COPY . .` 出現在相依安裝之前，任何原始檔變更都會讓相依層失效。調整順序，先複製相依 manifest：

```dockerfile
# 好：相依和原始碼分開快取
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
```

### Rollback 後資料庫遷移還套用在舊程式碼上

沒有遷移回滾的服務回滾會造成 schema/程式碼不匹配錯誤。遷移至少保持一個發佈週期向後相容（只做加法），並把 undo 腳本和遷移一起版本化：

```bash
# migrations/V20240315__add_nullable_column.sql       （前進）
# migrations/V20240315__add_nullable_column.undo.sql  （回退）
```

破壞性遷移（DROP COLUMN、ALTER NOT NULL）在舊版程式完全從所有環境退役之前絕不執行。

## Pipeline 最佳實務

1. **Fail fast**——快檢查（lint、單元測試）排在慢檢查（E2E、安全掃描）前
2. **平行執行**——獨立 job 並行跑以縮短總 pipeline 時間
3. **快取**——快取相依層和建置產物
4. **產物晉升**——build 一次，同一個產物晉升過所有環境
5. **環境一致**——staging 基礎設施盡量貼近 production
6. **密鑰管理**——用 secret store（Vault、AWS Secrets Manager、GitHub encrypted secrets），絕不硬編碼
7. **部署時段**——優先低流量時段；用閘門政策強制變更凍結期
8. **冪等部署**——確保重跑部署產生相同結果
9. **回滾自動化**——健康檢查或指標門檻失敗時自動觸發回滾
10. **標註部署**——把部署標記送到監控工具（Datadog、Grafana）供關聯

> 改編自 wshobson/agents 的 deployment-pipeline-design skill（MIT License）。
> 上游 `references/advanced-strategies.md` 有平台特定設定和進階模式。
