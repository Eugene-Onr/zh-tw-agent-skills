---
name: incident-runbook-templates
description: "建立結構化的事件回應 runbook，包含逐步程序、升級路徑和恢復動作。在建立服務中斷 runbook、資料庫事件程序、為凌晨三點的腦袋寫的逐步恢復指南、或統一多團隊升級矩陣時使用。Create structured incident response runbooks with step-by-step procedures, escalation paths, and recovery actions."
---

# 事件 Runbook 模板

涵蓋偵測、分診、緩解、解決和溝通的正式環境事件回應 runbook 模板。

## 何時使用

- 建立事件回應程序
- 建立服務專屬 runbook
- 建立升級路徑
- 記錄恢復程序
- 回應進行中的事件
- Onboard 值班工程師

## 核心概念

### 1. 事件嚴重度分級

| 嚴重度 | 影響 | 回應時間 | 範例 |
|--------|------|----------|------|
| **SEV1** | 完全中斷、資料遺失 | 15 分鐘 | 正式環境掛了 |
| **SEV2** | 重大降級 | 30 分鐘 | 關鍵功能壞掉 |
| **SEV3** | 輕微影響 | 2 小時 | 非關鍵 bug |
| **SEV4** | 最小影響 | 下一個工作日 | 外觀問題 |

### 2. Runbook 結構

```
1. 概觀與影響
2. 偵測與告警
3. 初步分診
4. 緩解步驟
5. 根本原因調查
6. 解決程序
7. 驗證與回滾
8. 溝通模板
9. 升級矩陣
```

## 模板一：服務中斷 Runbook

```markdown
# [服務名稱] 中斷 Runbook

## 概觀

**服務**: [服務名稱]
**負責團隊**: [團隊]
**Slack**: #[channel]
**PagerDuty**: [schedule]

**最後驗證**: YYYY-MM-DD | **負責人**: @owner | **檢視週期**: 每次 SEV1/SEV2 後

## 影響評估

- [ ] 哪些客戶受影響？
- [ ] 多少比例的流量受影響？
- [ ] 有沒有金錢影響？
- [ ] 爆炸半徑多大？

## 偵測

### 告警

- `[metric 條件]`（PagerDuty）
- `[metric 條件]`（Slack）

### 儀表板

- [儀表板連結]
- [錯誤追蹤連結]
- [依賴服務狀態連結]

## 初步分診（前 5 分鐘）

### 1. 評估範圍

```bash
# 檢查服務健康
kubectl get pods -n [ns] -l app=[service]

# 檢查最近部署
kubectl rollout history deployment/[service] -n [ns]

# 檢查錯誤率
curl -s "http://prometheus:9090/api/v1/query?query=..."
```

### 2. 快速健康檢查

- [ ] 連得到服務嗎？`curl -I https://.../health`
- [ ] 資料庫連線？查連線池指標
- [ ] 外部依賴？查第三方服務狀態頁
- [ ] 最近變更？查部署歷史

### 3. 初步分類

| 症狀 | 可能原因 | 去第幾節 |
|------|----------|----------|
| 所有請求失敗 | 服務掛了 | 4.1 |
| 高延遲 | 資料庫/依賴 | 4.2 |
| 部分失敗 | 程式 bug | 4.3 |
| 錯誤激增 | 流量暴衝 | 4.4 |

## 緩解程序

### 4.1 服務完全掛掉

```bash
# 步驟 1：查 pod 狀態
kubectl get pods -n [ns]

# 步驟 2：pod crash-looping 的話看 log
kubectl logs -n [ns] -l app=[service] --tail=100

# 步驟 3：查最近部署
kubectl rollout history deployment/[service] -n [ns]

# 步驟 4：懷疑是最近部署 → 回滾
kubectl rollout undo deployment/[service] -n [ns]

# 步驟 5：資源不足 → 擴容
kubectl scale deployment/[service] -n [ns] --replicas=N

# 步驟 6：驗證恢復
kubectl rollout status deployment/[service] -n [ns]
```

### 4.2 高延遲

```bash
# 步驟 1：查資料庫連線
kubectl exec -n [ns] deploy/[service] -- \
  curl localhost:8080/metrics | grep db_pool

# 步驟 2：查慢查詢
psql -h $DB_HOST -U $DB_USER -c "
  SELECT pid, now() - query_start AS duration, query
  FROM pg_stat_activity
  WHERE state = 'active' AND duration > interval '5 seconds'
  ORDER BY duration DESC;"

# 步驟 3：必要時終止長時間查詢
# 步驟 4：查外部依賴延遲
# 步驟 5：依賴慢 → 啟用 circuit breaker
```

### 4.3 部分失敗（特定錯誤）

```bash
# 步驟 1：找錯誤模式
kubectl logs -n [ns] -l app=[service] --tail=500 | \
  grep -i error | sort | uniq -c | sort -rn | head -20

# 步驟 2：查錯誤追蹤（Sentry 等）
# 步驟 3：特定端點 → 用 feature flag 關掉
# 步驟 4：資料問題 → 查最近資料變更
```

### 4.4 流量暴衝

```bash
# 步驟 1：查目前請求率
kubectl top pods -n [ns]

# 步驟 2：水平擴容
kubectl scale deployment/[service] -n [ns] --replicas=N

# 步驟 3：啟用 rate limiting
# 步驟 4：確認是攻擊 → 封鎖可疑 IP（NetworkPolicy）
```

## 驗證步驟

```bash
# 服務健康
curl -s https://.../health | jq

# 錯誤率回到正常
# 延遲可接受
# 關鍵流程 smoke test
./scripts/smoke-test.sh
```

## 回滾程序

```bash
# K8s 部署回滾
kubectl rollout undo deployment/[service] -n [ns]

# 資料庫遷移回滾（如適用）
./scripts/db-rollback.sh $VERSION

# Feature flag 回滾
```

## 升級矩陣

| 條件 | 升級給 | 聯絡方式 |
|------|--------|----------|
| > 15 分鐘未解決的 SEV1 | Engineering Manager | Slack |
| 懷疑資料外洩 | 資安團隊 | #security |
| 金錢影響 > 門檻 | 財務 + 法務 | oncall |
| 需要對客戶溝通 | 客服主管 | oncall |

## 溝通模板

### 初始通知（內部）

```
🚨 事件：[服務] 降級

嚴重度：SEV?
狀態：調查中
影響：[X% 請求失敗]
開始時間：[時間]
Incident Commander：[名字]

目前動作：
- 調查根本原因
- 擴容服務
- 監控儀表板

更新在 #[channel]
```

### 狀態更新

```
📊 更新：[事件]

狀態：緩解中
影響：[目前影響]
持續：N 分鐘

已採取行動：
- [動作]

下一步：
- [動作]

預計解決：~N 分鐘
```

### 解決通知（原因已確認時）

```
✅ 已解決：[事件]

持續時間：N 分鐘
影響：N 筆交易受影響
根本原因：[已確認的原因]

恢復動作：
- [動作]

後續：
- Postmortem 預計 [日期]
- Bug 修復進行中
```

### 解決通知（原因尚未確認時）

```
✅ 已解決：[事件]

持續時間：N 分鐘
影響：N 筆交易受影響
根本原因：尚未確認

未排除的假設：
- [假設 1]（證據：...；反證：...）
- [假設 2]（證據：...；反證：...）

恢復動作：
- HH:MM [動作]（尚未歸因）
- HH:MM [動作]（尚未歸因）

什麼能確認它：
- [驗證計畫]

後續：
- Postmortem 預計 [日期]
```

> 規則：狀態更新和解決通知裡，只有重現過或單一變更隔離出來的
> 原因才能寫成根本原因。否則寫「根本原因：尚未確認」並列出
> 未排除的假設和各自的確認方式。恢復動作另列一區，不要因為
> 回滾或 failover 剛好接近恢復時間就把功勞記給它。
```

## 模板二：資料庫事件 Runbook

```markdown
# 資料庫事件 Runbook

## 快速參考

| 問題 | 指令 |
|------|------|
| 查連線數 | `SELECT count(*) FROM pg_stat_activity;` |
| 終止查詢 | `SELECT pg_terminate_backend(pid);` |
| 查 replication lag | `SELECT extract(epoch from (now() - pg_last_xact_replay_timestamp()));` |
| 查鎖 | `SELECT * FROM pg_locks WHERE NOT granted;` |

## 連線池耗盡

```sql
-- 查目前連線（按狀態分組）
SELECT datname, usename, state, count(*)
FROM pg_stat_activity
GROUP BY datname, usename, state
ORDER BY count(*) DESC;

-- 找長時間執行的連線
SELECT pid, usename, datname, state, query_start, query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;

-- 終止閒置過久的連線
-- ⚠️ 先確認數量合理再執行
SELECT count(*) FROM pg_stat_activity
WHERE state = 'idle'
AND query_start < now() - interval '10 minutes';

SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state = 'idle'
AND query_start < now() - interval '10 minutes';
```

## Replication Lag

```sql
-- 查 replica 落後秒數
SELECT
  CASE
    WHEN pg_last_wal_receive_lsn() = pg_last_wal_replay_lsn() THEN 0
    ELSE extract(epoch from now() - pg_last_xact_replay_timestamp())
  END AS lag_seconds;

-- lag > 60s 時考慮：
-- 1. 查 primary/replica 間網路
-- 2. 查 replica 磁碟 I/O
-- 3. 無法恢復 → 考慮 failover
```

## 磁碟空間告急

```bash
# 查磁碟用量
df -h /var/lib/postgresql/data

# 找大表
psql -c "SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;"

# VACUUM 回收空間
psql -c "VACUUM FULL large_table;"

# 緊急：刪舊資料或擴充磁碟
```

## 疑難排解

### Runbook 步驟在 staging 能用、正式環境卻失敗

步驟常假設健康環境成立的前提條件，中斷時不成立。為 runbook 裡每個指令加前置檢查和「這個指令失敗時怎麼辦」註記：

```bash
# 步驟：檢查 pod 狀態
kubectl get pods -n payments

# 前置條件：kubectl 已設定、kubeconfig 指向正確叢集
# 如果失敗：執行 `aws eks update-kubeconfig --name prod-cluster --region us-east-1`
# 預期輸出：pods 在 Running 狀態
```

### 值班工程師慌了、跳步驟或順序錯

在 runbook 頂部加一個對應章節編號的編號檢查清單，讓回應者在壓力下不讀全文也能追蹤進度：

```markdown
## 快速檢查清單
- [ ] 1. 宣告事件嚴重度並開 war room
- [ ] 2. 檢查服務健康（第 4.1 節）
- [ ] 3. 檢查最近部署（第 4.1 節）
- [ ] 4. 懷疑是部署 → 回滾（第 4.1 節）
- [ ] 5. 發佈初始通知到 #channel
- [ ] 6. 超過 15 分鐘未解決 → 升級
```

### Runbook 過時——指令參照舊叢集名或端點

Runbook 會爛，因為靠手動更新。在頂部放「最後驗證」日期和負責人，並加 CI 檢查驗證所有 `curl` 端點和 `kubectl` context 名稱仍有效。

### 工程師埋頭苦幹時利害關係人溝通延遲

指派專職 incident communicator 角色（和 incident commander 分開），工作只有發狀態更新。溝通模板加固定議程：

```
每 15 分鐘更新（即使沒有新資訊）：
- 目前狀態（調查中 / 緩解中 / 監控中）
- 影響（什麼壞了、誰受影響、流量百分比）
- 我們正在做什麼
- 下次更新：15 分鐘後
```

### 資料庫指令執行錯誤造成額外停機

在破壞性 SQL 前加明確警告，並要求先檢查 dry-run 輸出：

```sql
-- ⚠️ 這會終止活躍連線。先確認數量。
-- DRY RUN（終止前先查數量）：
SELECT count(*) FROM pg_stat_activity WHERE state = 'idle' AND query_start < now() - interval '10 minutes';

-- 只在確認數量合理（< 50）後執行：
SELECT pg_terminate_backend(pid) FROM pg_stat_activity
WHERE state = 'idle' AND query_start < now() - interval '10 minutes';
```

## 相關 Skills

- `postmortem-writing`——事件解決後用 postmortem 模板記錄根本原因和預防行動
- `on-call-handoff-patterns`——結構化班次交接，讓接手者有完整脈絡

> 改編自 wshobson/agents 的 incident-runbook-templates skill（MIT License）。
> 上游 `references/details.md` 有完整模板庫。
