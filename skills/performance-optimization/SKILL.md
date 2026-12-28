---
name: performance-optimization
description: "跨前端、後端、查詢和資料庫最佳化應用程式效能。當存在效能需求、懷疑效能回歸、Core Web Vitals 或載入時間需要改善、N+1 查詢模式需要修、或 profiling 揭示瓶頸時使用。當被問「程式碼為什麼慢」「怎麼讓它變快」時使用，即使程式碼是內嵌貼上的、修法看起來很明顯。Optimizes application performance across frontend, backend, queries, and databases."
---

# 效能最佳化

## 概觀

先量測再最佳化。沒有量測的效能工作是猜測——猜測導致過早最佳化，增加複雜度卻沒改善重點。先 profiling、找出真正的瓶頸、修它、再量一次。只最佳化量測證明有關係的東西。

## 何時使用

- 規格裡有效能需求（載入時間預算、回應時間 SLA）
- 使用者或監控回報慢
- Core Web Vitals 分數低於門檻
- 懷疑某個變更引入回歸
- 建置處理大量資料或高流量的功能

**何時不用：** 有證據顯示有問題之前不要最佳化。過早最佳化增加的複雜度，代價大於它換來的效能。

## Core Web Vitals 目標

| 指標 | 好 | 需改善 | 差 |
|------|-----|--------|-----|
| **LCP**（最大內容繪製） | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| **INP**（互動到下次繪製） | ≤ 200ms | ≤ 500ms | > 500ms |
| **CLS**（累積版面位移） | ≤ 0.1 | ≤ 0.25 | > 0.25 |

## 最佳化流程

```
1. 量測  → 用真實資料建立基線
2. 識別  → 找出真正的瓶頸（不是假設的）
3. 修    → 處理特定瓶頸
4. 驗證  → 再量一次；留或回滾
5. 防護  → 加監控或測試防回歸
```

### 步驟 1：量測

兩種互補方法——都用：

- **合成（Lighthouse、DevTools Performance tab）：** 受控條件、可重現。適合 CI 回歸偵測和隔離特定問題。
- **RUM（web-vitals 函式庫、CrUX）：** 真實條件下的真實使用者資料。驗證修復真的改善了使用者體驗必須用它。

**前端：**
```javascript
// 合成：Chrome DevTools 裡的 Lighthouse（或 CI）
// Chrome DevTools → Performance tab → Record
// Chrome DevTools MCP → Performance trace

// RUM：程式碼裡的 Web Vitals 函式庫
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```

**後端：**
```javascript
// 回應時間 log
// APM（Application Performance Monitoring）
// 帶計時的資料庫查詢 log

// 簡單計時
console.time('db-query');
const result = await db.query(...);
console.timeEnd('db-query');
```

### 從哪裡開始量測

用症狀決定先量什麼：

```
什麼慢？
├── 首次頁面載入
│   ├── 大 bundle？→ 量 bundle 大小，查 code splitting
│   ├── Server 回應慢？→ 在 DevTools Network waterfall 量 TTFB
│   │   ├── DNS 久？→ 已知 origin 加 dns-prefetch / preconnect
│   │   ├── TCP/TLS 久？→ 啟用 HTTP/2，查 edge 部署、keep-alive
│   │   └── 等待（server）久？→ profile 後端，查查詢和快取
│   └── render-blocking 資源？→ 查 network waterfall 的 CSS/JS 阻塞
├── 互動卡
│   ├── 點擊時 UI 凍結？→ profile 主執行緒，找長任務（>50ms）
│   ├── 表單輸入延遲？→ 查重繪、受控元件開銷
│   └── 動畫卡頓？→ 查 layout thrashing、強制 reflow
├── 導航後的頁面
│   ├── 資料載入？→ 量 API 回應時間，查 waterfall
│   └── 客戶端渲染？→ profile 元件渲染時間，查 N+1 fetch
└── 後端 / API
    ├── 單一端點慢？→ profile 資料庫查詢，查索引
    ├── 所有端點慢？→ 查連線池、記憶體、CPU
    └── 間歇慢？→ 查 lock 競爭、GC 暫停、外部依賴
```

### 步驟 2：識別瓶頸

各類別的常見瓶頸：

**前端：**

| 症狀 | 可能成因 | 調查 |
|------|----------|------|
| LCP 慢 | 大圖、render-blocking 資源、慢 server | 查 network waterfall、圖片大小 |
| 高 CLS | 沒尺寸的圖、晚載入內容、字型位移 | 查 layout shift 歸因 |
| INP 差 | 主執行緒重 JS、大 DOM 更新 | 查 Performance trace 的長任務 |
| 初始載入慢 | 大 bundle、多網路請求 | 查 bundle 大小、code splitting |

**後端：**

| 症狀 | 可能成因 | 調查 |
|------|----------|------|
| API 回應慢 | N+1 查詢、缺索引、未最佳化查詢 | 查資料庫查詢 log |
| 記憶體成長 | 洩漏參照、無界快取、大 payload | Heap snapshot 分析 |
| CPU 尖峰 | 同步重計算、regex backtracking | CPU profiling |
| 高延遲 | 缺快取、冗餘計算、網路跳數 | 沿堆疊追蹤請求 |

### 步驟 3：修瓶頸

只修步驟 2 識別出的那一個，別的都不動。下面反模式是常見嫌疑犯；每條給規則和可辨識的簽名，並連到上游 `references/optimization-patterns.md` 的實作修法。寫到那段程式碼時再開需要的那條，不是提前。

**後端**

- **N+1 查詢。** 每列一個查詢是最常見的後端瓶頸。在同一個查詢取回關聯（join/include），不要在迴圈裡查。[模式](上游 references/optimization-patterns.md#n1-queries-backend)。
- **無界資料抓取。** 每個列表端點都要分頁加 limit 和穩定排序。[模式](上游 references/optimization-patterns.md#unbounded-data-fetching)。
- **忽略索引的查詢。** 「加個索引」是猜測；`EXPLAIN ANALYZE` 是量測。預期索引卻看到 `Seq Scan`、`rows=` 估計差一個數量級、掃描上方有 `Sort` 節點，各自指向不同修法；`rows=` 估計差意味著統計過期，要跑 `ANALYZE` 而不是加索引。照查詢形狀建索引（等值欄位在前，然後範圍或排序欄位）。普通索引幫不了低選擇性主導值的查詢（partial index 服務稀有值）、前導萬用字元（需要 trigram 或全文）、或對欄位套函式（索引表達式，如 `WHERE lower(email) = ?`），而且每個索引都永久稅每次寫入。之後重跑 plan；沒改變 plan 的索引就是回滾。[模式](上游 references/optimization-patterns.md#queries-that-ignore-their-index)。
- **連線池耗盡。** 簽名：*所有*端點同時變慢、時間花在等連線而不是執行、資料庫顯示多是閒置 session。每 process 一個連線池，`instances × max` 要低於資料庫連線上限。更大不是更快；它把佇列搬到資料庫、那裡更難看見。實例數無界時（serverless、autoscaling），用代理多工（pgbouncer、RDS Proxy）而不是調高 `max`。[模式](上游 references/optimization-patterns.md#connection-pool-exhaustion)。
- **缺快取。** 快取產生昂貴、讀取遠多於變更的東西；快取本來就快的查詢只是加一個網路跳數和一個過期 bug 換不到東西。刻意選層（process 內、共享、CDN）。每個改變回應的輸入都屬於 key（租戶、語系、權限、feature flag）：漏掉檢視者的 key 就是把一個使用者的資料送給另一個的方式。選一種失效策略（TTL、事件或 tag、版本化 key）並明確說出可接受的過期窗口。熱點 key 防 stampede：serve stale 讓一個請求重算，或讓並發 miss 在單一 in-flight promise 後面合併。絕不快取必須新鮮的東西（餘額、權限、結帳時庫存）。[模式](上游 references/optimization-patterns.md#missing-caching-backend)；請求合併、寫入策略和負快取見上游 `references/shared/performance-checklist.md`。

**前端**

- **缺圖片最佳化。** 每張圖宣告 `width` 和 `height`（CLS）。LCP 圖片給 `fetchpriority="high"`，用 `<picture>` 提供現代格式（AVIF、WebP），`srcset`/`sizes` 做解析度切換；below-the-fold 圖片給 `loading="lazy"` 和 `decoding="async"`。[模式](上游 references/optimization-patterns.md#missing-image-optimization-frontend)。
- **不必要的重繪。** render 中建立的物件或函式每次都是新參照，讓收到它的每個子元件重繪。常數提升；`React.memo` 和 `useMemo` 留給 profile 顯示昂貴的工作，濫用本身就是成本。[模式](上游 references/optimization-patterns.md#unnecessary-re-renders-react)。
- **大 bundle。** 現代 bundler 自己會對 ESM named import 做 tree-shaking；真正的收益是路由級 code splitting 和把重、少用的功能 lazy-load 到 `Suspense` 後面。改 import 風格前先 profile。[模式](上游 references/optimization-patterns.md#large-bundle-size)。

### 步驟 4：驗證（留或回滾）

修復在你重新量測之前只是假設。這步決定它活不活得下來。

**用量基線的方式重量：** 同指令、同條件、同固定預算（wall-clock、樣本數或請求數）。冷快取量的基線對暖快取量的結果，量的是快取不是你的變更。

**一次只改一個。** 三個一起落地的最佳化產生一個數字，你無法歸因。如果必須一起出貨，先各自隔離量測。

**打敗雜訊，不只是平均。** 重複量測並把 delta 和 run-to-run 變異比。±5% 變異內的 3% 增益不是增益；那是另一個樣本。

然後嚴格決定：

| 結果 vs. 基線 | 動作 |
|---|---|
| 超過門檻、測試綠 | **留。** commit 訊息附前後數字。 |
| 在雜訊內（無可量測變化） | **回滾。** |
| 更差 | **回滾。** |
| 改善了，但測試紅了 | **回滾。** 穿著贏家衣服的回歸。 |

**「中性」是回滾，不是保留。** 這是團隊跳過的一步：變更已寫好，丟掉感覺浪費，於是它沒量測就落地，程式碼庫累積從沒買到東西的複雜度。你留的程式碼你永遠維護。讓它自我付錢。

**正確性擋在指標前面。** 套件保持綠燈*且*數字動了。靠丟掉產品需要的工作贏的「最佳化」（跳過驗證、快取必須新鮮的東西、移除承重的 `await`）是回歸，不是贏。

#### 記下每次嘗試，包括回滾的

回滾的工作在 git 歷史留不下痕跡，這正是同一個死掉的想法下季又被試的原因。記一個短 ledger，讓丟棄的想法保持丟棄：

| 想法 | 基線 → 結果 | 判定 | 原因 |
|---|---|---|---|
| Memoize row 元件 | INP 240ms → 235ms | 回滾 | 在雜訊內（±15ms）。列不是瓶頸。 |
| 虛擬化列表 | INP 240ms → 90ms | 保留 | trace 裡長任務消失。 |
| Preconnect API origin | LCP 2.8s → 2.8s | 回滾 | 本來就同源。 |

PR 描述裡一節或 repo 裡的 `PERF.md` 都行。重要的是下一個人（或下一個 agent）在提實驗前讀它，不會重跑已失敗的。

### 步驟 5：防止回歸

防護使用者真正感受到的指標，不是每個可用數字。用證明了修復的同一個 LCP、INP、p95 延遲或其他主要指標。

對客戶可見的表面用兩個互補層：

- **合成 CI 閘門：** 合併前用效能預算抓可重現回歸。重複量測或比較中位數/趨勢，讓正常 run-to-run 變異不把閘門變成 flaky check。
- **實地監控：** 對 RUM 資料的有意義 p75 變動告警。用歸因的 `web-vitals` 資料定位成因；CrUX 滾動窗口當確認而不是即時告警。

任一防護響時，回步驟 1 建立新基線，再提修復。

**設預算並強制：**

```
JavaScript bundle：< 200KB gzipped（初始載入）
CSS：< 50KB gzipped
圖片：< 200KB 每張（above the fold）
字型：< 100KB 總計
API 回應時間：< 200ms（p95）
可互動時間：4G 下 < 3.5s
Lighthouse Performance 分數：≥ 90
```

**CI 強制：**
```bash
# Bundle 大小檢查
npx bundlesize --config bundlesize.config.json

# Lighthouse CI。CLI 套件是 @lhci/cli；npm 上的 lhci 不是它。
npx --package=@lhci/cli lhci autorun
```

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「之後再最佳化」 | 效能債複利。現在修明顯反模式，微最佳化延後。 |
| 「在我電腦上很快」 | 你的電腦不是使用者的。在代表性硬體和網路上 profile。 |
| 「這個最佳化很明顯」 | 沒量測你不知道。先 profile。 |
| 「使用者察覺不到 100ms」 | 研究顯示 100ms 延遲影響轉換率。使用者察覺得比你想的多。 |
| 「框架會處理效能」 | 框架防一些問題，但修不了 N+1 查詢或超大 bundle。 |
| 「查詢慢，加個索引」 | 先讀 plan。索引可能已存在但用不了，而且每個索引永久稅寫入。 |
| 「快取就好」 | 快取本來就便宜的呼叫換不到東西還加過期 bug。快取昂貴*且*讀遠多於寫的東西。 |
| 「連線不夠，提高池大小」 | 比資料庫能服務的更大的池把佇列搬到更難看見的地方。找出佔著連線的東西。 |
| 「沒幫多少忙，但也沒壞處」 | 中性的變更是回滾。你永遠付維護費卻什麼都沒拿到。 |
| 「已經寫了，不如留著」 | 沉沒成本。量測不在乎變更花多久寫。 |
| 「改善很明顯，不用再量」 | 那再量很便宜而且證明它。沒量過的勝利就是中性複雜度落地的方式。 |

## 警訊

- 沒有 profiling 資料支持的最佳化
- 資料抓取中的 N+1 查詢模式
- 加索引但沒有前後 query plan 證明
- 快取 key 漏掉回應相依的輸入（租戶、語系、檢視者）
- 沒有聲明過期窗口和失效策略的快取
- 因耗盡而調高連線池大小，沒找出佔著連線的東西
- 沒有分頁的列表端點
- 沒有尺寸、lazy loading 或響應式大小的圖片
- 無審查就成長的 bundle 大小
- 正式環境沒有效能監控
- 到處都是 `React.memo` 和 `useMemo`（濫用和不用一樣糟）
- 沒有重量測支持就留的最佳化
- 多個最佳化打包成一次量測，無法歸因單一變更
- 需要改測試、跳過或刪掉測試才成立的「贏」
- 同一個失敗的最佳化被試了不止一次，因為沒人記第一次嘗試

## 驗證

任何效能相關變更之後：

- [ ] 有前後量測（具體數字）
- [ ] 結果用和基線相同方式重量（同指令、同條件）
- [ ] 改善超過 run-to-run 變異，不只是平均
- [ ] 沒打敗基線的變更被回滾，不是當中性留著
- [ ] 嘗試有記錄，留和回滾都記，死掉的想法不會重跑
- [ ] 特定瓶頸已識別並處理
- [ ] Core Web Vitals 在「好」門檻內
- [ ] Bundle 大小沒有顯著增加
- [ ] 新資料抓取程式碼沒有 N+1 查詢
- [ ] 新索引有前後 query plan 支持，寫入成本已考量
- [ ] 新快取說明它的 key 是什麼、怎麼過期
- [ ] 量到的客戶可見指標有能偵測回歸的合成預算或實地監控
- [ ] 既有測試仍通過（最佳化沒弄壞行為）

> 改編自 addyosmani/agent-skills 的 performance-optimization skill（MIT License）。上游有 `references/optimization-patterns.md` 和 `references/shared/performance-checklist.md` 詳細模式與檢查清單。
