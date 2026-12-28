# 條件式等待

## 概觀

Flaky 測試常用任意延遲猜時序。這製造競爭條件：測試在快電腦過、在負載或 CI 下失敗。

**核心原則：** 等你真正關心的條件，不是猜它要多久。

## 何時使用

```
測試用 setTimeout/sleep？
├── 在測試時序行為？（debounce、throttle 間隔）
│   └── 是 → 記錄為什麼需要 timeout
└── 否 → 用條件式等待
```

**何時用：**
- 測試有任意延遲（`setTimeout`、`sleep`、`time.sleep()`）
- 測試 flaky（有時過、有時負載下敗）
- 平行跑時測試 timeout
- 等非同步操作完成

**不要用時：**
- 測試實際時序行為（debounce、throttle 間隔）
- 用任意 timeout 時永遠記錄為什麼

## 核心模式

```typescript
// ❌ BEFORE: 猜時序
await new Promise(r => setTimeout(r, 50));
const result = getResult();
expect(result).toBeDefined();

// ✅ AFTER: 等條件
await waitFor(() => getResult() !== undefined);
const result = getResult();
expect(result).toBeDefined();
```

## 快速模式

| 情境 | 模式 |
|------|------|
| 等事件 | `waitFor(() => events.find(e => e.type === 'DONE'))` |
| 等狀態 | `waitFor(() => machine.state === 'ready')` |
| 等數量 | `waitFor(() => items.length >= 5)` |
| 等檔案 | `waitFor(() => fs.existsSync(path))` |
| 複雜條件 | `waitFor(() => obj.ready && obj.value > 10)` |

## 實作

通用輪詢函式：
```typescript
async function waitFor<T>(
  condition: () => T | undefined | null | false,
  description = 'condition',
  timeoutMs = 5000
): Promise<T> {
  const startTime = Date.now();

  while (true) {
    const result = condition();
    if (result) return result;

    if (Date.now() - startTime > timeoutMs) {
      throw new Error(`Timeout waiting for ${description} after ${timeoutMs}ms`);
    }

    await new Promise(r => setTimeout(r, 10)); // Poll every 10ms
  }
}
```

完整實作含領域 helper（`waitForEvent`、`waitForEventCount`、`waitForEventMatch`）來自真實除錯 session，見上游 `condition-based-waiting-example.ts`。

## 常見錯誤

**❌ 輪詢太快：** `setTimeout(check, 1)`——浪費 CPU
**✅ 修：** 每 10ms 輪詢

**❌ 沒 timeout：** 條件永不滿足就無限迴圈
**✅ 修：** 永遠含 timeout 和清楚錯誤

**❌ 過期資料：** 迴圈前快取狀態
**✅ 修：** 迴圈內呼叫 getter 拿新鮮資料

## 任意 Timeout 什麼時候才對

```typescript
// Tool ticks every 100ms — need 2 ticks to verify partial output
await waitForEvent(manager, 'TOOL_STARTED'); // First: wait for condition
await new Promise(r => setTimeout(r, 200));   // Then: wait for timed behavior
// 200ms = 2 ticks at 100ms intervals — documented and justified
```

**要求：**
1. 先等觸發條件
2. 基於已知時序（不是猜）
3. 註解解釋為什麼

## 實際影響

來自除錯 session（2025-10-03）：
- 修了 3 個檔案的 15 個 flaky 測試
- 通過率：60% → 100%
- 執行時間：快 40%
- 不再有競爭條件

> 改編自 obra/superpowers 的 condition-based-waiting skill（MIT License）。
