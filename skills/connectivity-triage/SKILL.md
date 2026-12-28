---
name: connectivity-triage
description: "在除錯進行中的 macOS 連線失敗、API 或 MCP 服務 timeout 或斷線、DNS 解析失敗或不一致、視訊通話或互動流量封包遺失或延遲時使用。用內建的非破壞性工具，把故障域隔離成本機 LAN、DNS、上游路徑、遠端服務/應用程式四類。Use when debugging active macOS connectivity failures, DNS resolution failures, or packet loss and latency."
---

# 連線分診（Connectivity Triage）

在不改動網路設定的情況下定位進行中的連線失敗。蒐集最小有用的證據集、區分觀察與推論，並在故障域清楚到足以採取下一個安全動作時停止。

## 何時使用

當 macOS 端點出現以下進行中症狀時使用此流程：

- API、網站或 MCP 服務 timeout 或斷線
- DNS 查詢失敗或名稱解析不一致
- 封包遺失、延遲或不穩定的互動流量
- 某個應用程式看起來離線但其他流量正常
- 不確定問題在本機、上游還是服務端

這是**診斷**流程，不是修復流程。在確認故障域之前，不要改介面狀態、DNS 設定、VPN/防火牆設定或遠端服務狀態。

## 快速決策流程

從症狀往最窄的判別檢查推進：

```
症狀
  → 本機連結 / LAN 證據
  → DNS 設定與解析行為
  → 目的地可達性
  → 路徑品質
  → 應用程式 / 服務時序
  → 故障域評估
```

證據已足夠時提早停止。不要機械式地每個探針都跑。

### 1. 定義症狀

記錄受影響的應用程式或行程、目的地主機名或 URL、失敗開始時間、是持續還是間歇、以及不相關的目的地是否還正常。

如果症狀是應用程式特定的，保留應用程式實際使用的主機名或 URL。測一個不相關的公開網站能證明一般連線正常，但證明不了受影響的服務健康。

### 2. 檢查本機連結 / LAN 證據

有的話，跑一次有時限的 `networkQuality` 取樣取得廣泛的回應性和吞吐量訊號。`networkQuality` 不可用就繼續；它是選用的。

如果有已知的本機閘道或同 LAN 目標，把對本機目標的短 `ping` 取樣和對遠端目的地的短取樣比較。不要編造閘道位址。如果不知道本機目標，LAN 段維持未證明，繼續。

```bash
ping -c 5 <known-local-target>
ping -c 5 <destination>
```

### 3. 區分 DNS 設定和 DNS 行為

檢查系統 resolver 狀態，尤其涉及 VPN、split DNS 或 scoped resolver 時：

```bash
scutil --dns
```

然後用有時限的 DNS 查詢直接測目的地名稱：

```bash
dig +time=2 +tries=1 <hostname>
```

這兩者是不同證據。`scutil --dns` 顯示 resolver 設定；`dig` 顯示查詢行為。查詢成功不代表回傳的端點可達。

### 4. 測可達性和路徑品質

當 ICMP 是有用訊號時用短 `ping` 取樣：

```bash
ping -c 5 <destination>
```

主機名有解析的話，只有在有助於區分 DNS 行為和路徑失敗時才另外測回傳的位址。如果目前解析失敗，只有在位址是先前從可信的事件證據觀察到的時候才用它；否則位址層級的可達性維持未知。

當路徑可見性能減少不確定性時，用有時限的數字版 traceroute：

```bash
traceroute -n -q 1 -m 20 <destination>
```

沉默或變動的 hop 是觀察，不是該 hop 壞掉的證明。路由器可能過濾或限速 traceroute 流量，同時正常轉發應用程式流量。

### 5. 檢查受影響應用程式的即時網路活動

問題是行程特定的時，用有時限的 `nettop` 擷取，不要無限盯著：

```bash
nettop -n -L 3 -p <process-name-or-pid>
```

用它確認行程是否在開連線、用哪些端點、流量有沒有在走。看不到活動可能代表應用程式根本沒嘗試連線；它本身不指出原因。

### 6. 計時應用程式路徑

對 HTTP(S)，當有安全的唯讀請求可用時，對實際受影響的端點用 curl phase timing。確認事件提供的端點是完整的 `http://` 或 `https://` URL、保留原 scheme、URL 作為一個帶引號的引數傳入，不要把任意事件文字插進 shell 指令：

```bash
curl -sS -o /dev/null \
  -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' \
  --connect-timeout 5 --max-time 15 '<affected-http-or-https-url>'
```

各 phase 做比較式解讀。TTFB 高可能包含伺服器處理時間，所以它不是網路延遲的證明。

## 證據規則

把結論標為以下其中一種：

- **Observed（觀察）**——直接由指令輸出或使用者提供的證據支持。
- **Inferred（推論）**——把觀察相關聯後最可能的解釋。
- **Unknown（未知）**——目前證據沒有建立起來。

絕不把單一探針當成根本原因的證明。特別是：

- `ping` 失敗可能反映 ICMP 被過濾，而不是中斷
- `ping` 成功不證明應用程式健康
- traceroute 不回應的 hop 不證明那些路由器封包遺失
- DNS 解析成功不證明可達性
- HTTP first-byte 時間高可能被遠端應用程式處理主導

觀察互相矛盾時，寧可 `inconclusive` 也不要自信的猜測。

## 故障域評估

恰好回傳一個主要類別：

- `local-link/LAN`——證據在本機網路邊界前或邊界處退化
- `DNS`——resolver 設定或查詢行為比路徑證據更能解釋失敗
- `upstream-path`——本機證據健康，且相關的路徑證據在 LAN 之外退化
- `remote-service/application`——傳輸/路徑證據足夠健康，但受影響的服務或行程行為仍異常
- `inconclusive`——目前證據無法分開剩下的故障域

信心用定性：`low`、`medium`、`high`。信心反映證據品質和相關性，不是嚴重度。

## 事件結果格式

### 症狀

重述進行中的失敗和受影響的目的地/應用程式。

### 觀察

只列相關的量測，包括重要的不可用或被阻擋的證據。清楚標示觀察、推論和未知。

### 故障域評估

回報類別、信心，以及一段附證據連結的簡短解釋。

### 下一個最安全的檢查

給一個最能減少不確定性的診斷動作。除非使用者另外要求修復，否則不要跳到設定變更。

## 安全與邊界

診斷期間不要：

- 改介面狀態或重啟網路服務
- 編輯 resolver 設定或清 DNS cache
- 修改防火牆或 VPN 設定
- 安裝套件或要求 Homebrew
- 對遠端服務送出改狀態的請求
- 跑無時限或高量的探針，而一個有時限的取樣就能回答問題

部分探針、被阻擋的 ICMP、VPN、captive portal、scoped DNS、proxy、端點管控和暫時性失敗，都是證據限制，不是診斷。

## 詳細解讀

指令逐一的解讀、模糊情況處理、間歇性失敗指引和實例，見上游
`references/details.md`（wshobson/agents `plugins/incident-response/skills/connectivity-triage/`）。

## 相關 Skills

- `incident-runbook-templates`——把重複出現的連線事件變成可重複的回應程序
- `on-call-handoff-patterns`——在回應者交接間保留進行中的連線證據
- `postmortem-writing`——事件後記錄已確認原因和修正行動

> 改編自 wshobson/agents 的 connectivity-triage skill（MIT License）。
