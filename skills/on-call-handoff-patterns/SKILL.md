---
name: on-call-handoff-patterns
description: "值班交接的最佳實務：脈絡轉移、升級程序與文件。在交接值班責任、撰寫班次摘要、事件進行中交接、為新值班工程師 onboard、或稽核改進交接品質時使用。Master on-call shift handoffs with context transfer, escalation procedures, and documentation."
---

# 值班交接模式（On-Call Handoff Patterns）

值班班次轉換的有效模式，確保連續性、脈絡轉移和跨班次的可靠事件回應。

## 何時使用

- 移交值班責任
- 撰寫班次交接摘要
- 記錄進行中的調查
- 建立值班輪值程序
- 改進交接品質
- 為新值班工程師 onboard

## 核心概念

### 1. 交接組成

| 組成 | 目的 |
|------|------|
| **進行中的事件** | 現在壞掉的東西 |
| **進行中的調查** | 正在除錯的問題 |
| **最近的變更** | 部署、設定 |
| **已知問題** | 已有的 workaround |
| **即將到來的事件** | 維護、發佈 |

### 2. 交接時機

```
建議：班次之間重疊 30 分鐘

交出方：
├── 15 分鐘：寫交接文件
└── 15 分鐘：和接手方 sync call

接手方：
├── 15 分鐘：讀交接文件
├── 15 分鐘：和交出方 sync call
└── 5 分鐘：驗證告警設定
```

## 模板

### 模板一：班次交接文件

```markdown
# 值班交接：[團隊名稱]

**交出**: @alice（YYYY-MM-DD 至 YYYY-MM-DD）
**接手**: @bob（YYYY-MM-DD 至 YYYY-MM-DD）
**交接時間**: YYYY-MM-DD HH:MM UTC

---

## 🔴 進行中的事件

### [無進行中事件 / 事件列表]

每個進行中事件包含：

- **狀態**：Investigating / Mitigating / Monitoring
- **開始時間**與**影響**
- **脈絡**：已知什麼、懷疑什麼
- **下一步**：具體可勾選的事項
- **資源**：dashboard、Slack thread、ticket 連結

---

## 🟡 進行中的調查

[同上格式：狀態、開始時間、影響、脈絡、下一步、資源]

---

## 🟢 本班次已解決

[每個已解決事件：持續時間、根本原因、解法、postmortem 連結、後續 ticket]

---

## 📋 最近變更

### 部署

| 服務 | 版本 | 時間 | 備註 |
|------|------|------|------|

### 設定變更

- [日期]：[變更內容]

### 基礎設施

- [日期]：[變更內容]

---

## ⚠️ 已知問題與 Workaround

[每個：問題描述、workaround、ticket 編號與優先級]

---

## 📅 即將到來的事件

| 日期 | 事件 | 影響 | 聯絡人 |
|------|------|------|--------|

---

## 📞 升級提醒

| 問題類型 | 第一升級 | 第二升級 |
|----------|----------|----------|
| ... | ... | ... |

---

## 🔧 快速參考

### 常用指令

```bash
# 檢查服務健康
kubectl get pods -A | grep -v Running

# 最近部署
kubectl get events --sort-by='.lastTimestamp' | tail -20

# 資料庫連線數
psql -c "SELECT count(*) FROM pg_stat_activity;"
```

### 重要連結

- [Runbooks](URL)
- [服務目錄](URL)
- [事件 Slack 頻道](URL)
- [值班排程](URL)

---

## 交接檢查清單

### 交出方

- [ ] 記錄進行中的事件
- [ ] 記錄進行中的調查
- [ ] 列出最近變更
- [ ] 註記已知問題
- [ ] 加入即將到來的事件
- [ ] 和接手方 sync 過

### 接手方

- [ ] 讀完本文件
- [ ] 參加 sync call
- [ ] 驗證 PagerDuty 路由到你
- [ ] 驗證 Slack 通知正常
- [ ] 檢查 VPN/存取權限
- [ ] 看過關鍵 dashboard
```

### 模板二：快速交接（非同步）

```markdown
# 快速交接：@alice → @bob

## TL;DR
- 無進行中事件
- 1 個調查進行中（API timeout，見 ENG-1234）
- 明天有大版本（MM/DD）——做好有狀況的準備

## 觀察清單
1. HH:MM–HH:MM UTC 的 API latency（備份視窗）
2. Auth 服務記憶體（超過 80% 考慮重啟）

## 最近
- 昨天部署了 api-gateway vX.Y.Z（穩定）
- rate limit 調高到 N RPS

## 即將到來
- MM/DD HH:MM - DB 維護（N 分鐘唯讀）
- MM/DD HH:MM - vX.0 發佈

## 有問題嗎？
我今天 HH:MM 前都在 Slack 上。
```

### 模板三：事件中交接（進行中事件）

```markdown
# 事件交接：[服務/系統名稱]

**事件開始**: YYYY-MM-DD HH:MM UTC
**目前狀態**: Mitigating
**嚴重度**: SEV?

---

## 目前狀態

- 錯誤率：X%（從 Y% 降下來）
- 進行中的緩解：[做了什麼]
- 預計解決：~N 分鐘

## 我們知道什麼

1. [已確認的事實]
2. [觸發因素]
3. [貢獻因素]

## 我們做了什麼

- [已執行的緩解措施，按時間順序]

## 接下來要做什麼

1. [監控什麼、預期什麼]
2. [什麼情況升級給誰]
3. [穩定後的下一步]

## 關鍵人物

- Incident Commander: @outgoing（交接中）
- Comms Lead: @name
- Technical Lead: @incoming

## 溝通狀態

- 狀態頁：最後更新時間
- 客服：已通知 / 未通知
- 高層：已知悉 / 未知悉
```

## 疑難排解

**接手工程師因交接文件不完整而漏掉關鍵問題。**
把交出方檢查清單當閘門：每個章節至少有一筆（或明確寫「無」）之前不算交接完成。把不完整的交接列為無責備 postmortem 的行動項。

**時區差距讓 30 分鐘 sync call 做不到。**
退回非同步快速交接模板（模板二）。用一段 Loom 或語音留言走一遍觀察清單補強。確保接手方有直接聯絡管道可以問後續問題。

**接手工程師接手進行中事件後立刻不知所措。**
專門用事件交接模板（模板三）。交出方在交接後即使下班也在 Slack 待命 15 分鐘回答釐清問題。

**各團隊交接文件格式不一致。**
全組織統一採用班次交接模板，完成的交接存到共享位置（wiki、Notion、Confluence）。在 PagerDuty 的值班排程條目上連結每份交接。

**接手方在交出方登出前無法驗證告警是否正常。**
加一個標準步驟：交出方發一個測試告警，確認接手方在 PagerDuty 和 Slack 都收到，才結束重疊時段。

## 相關 Skills

- `incident-runbook-templates`——交接進行中事件時用的 runbook
- `postmortem-writing`——把本班次解決的事件寫成結構化 postmortem

> 改編自 wshobson/agents 的 on-call-handoff-patterns skill（MIT License）。
> 上游 `references/details.md` 有完整版模板（含 checklist 細節）。
