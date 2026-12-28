---
name: frontend-ui-engineering
description: "建置 production 品質、可存取、響應式的使用者介面。建或改介面和頁面、建元件、實作版面、滿足 WCAG 無障礙要求、管理狀態、或產出需要看起來像 production 品質而不是 AI 生成時使用。Builds production-quality, accessible, responsive user-facing UIs."
---

# 前端 UI 工程

## 概觀

建 production 品質的使用者介面——可存取、高效能、視覺精緻。目標是看起來像頂級公司有設計感的工程師建的 UI，不是 AI 生成的。這意味著真正的設計系統遵循、適當的無障礙、深思熟慮的互動模式，沒有通用「AI 美學」。

## 何時使用

- 建新 UI 元件或頁面
- 修改既有使用者介面
- 實作響應式版面
- 加互動或狀態管理
- 修視覺或 UX 問題

## 用專案有的驗證

跑專案自己的測試、型別檢查或 lint 指令。不要為了檢查工作而安裝框架、測試 runner 或型別檢查器；專案沒有的話，對照[驗證](#驗證)清單審程式碼，並說明你無法跑什麼。

## 元件架構

### 檔案結構

元件相關的東西全部同置：

```
src/components/
  TaskList/
    TaskList.tsx          # Component implementation
    TaskList.test.tsx     # Tests
    TaskList.stories.tsx  # Storybook stories (if using)
    use-task-list.ts      # Custom hook (if complex state)
    types.ts              # Component-specific types (if needed)
```

### 元件模式

**偏好組合勝過設定：**

```tsx
// Good: Composable
<Card>
  <CardHeader>
    <CardTitle>Tasks</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// Avoid: Over-configured
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**保持元件聚焦：**

```tsx
// Good: Does one thing
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**資料抓取和呈現分離：**

```tsx
// Container: handles data
export function TaskListContainer() {
  const { tasks, isLoading, error, refetch, toggleTask, deleteTask } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} onToggle={toggleTask} onDelete={deleteTask} />;
}

// Presentation: handles rendering
export function TaskList({ tasks, onToggle, onDelete }: { tasks: Task[] } & Pick<TaskItemProps, 'onToggle' | 'onDelete'>) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} onToggle={onToggle} onDelete={onDelete} />)}
    </ul>
  );
}
```

## 狀態管理

**選能運作的最簡單方法：**

```
Local state (useState)           → Component-specific UI state
Lifted state                     → Shared between 2-3 sibling components
Context                          → Theme, auth, locale (read-heavy, write-rare)
URL state (searchParams)         → Filters, pagination, shareable UI state
Server state (React Query, SWR)  → Remote data with caching
Global store (Zustand, Redux)    → Complex client state shared app-wide
```

**避免超過 3 層的 prop drilling。** 如果你在替沒用到的元件傳 props，引入 context 或重組元件樹。

## 設計系統遵循

### 參考導向的 UI 品質

產品需要獨特視覺方向時，選版面前先收集證據：

1. 搜可信的參考目錄或用產品團隊提供的參考。
2. 研究兩三個相關畫面。記錄層級、密度、導航、控制項、響應式行為和互動狀態的決定。
3. 把那些決定轉成實作前的短設計契約。點名畫面的工作、主要動作、必要狀態、響應式規則和要拒絕的模式。
4. 用產品自己的元件、tokens、內容和視覺語言重建有用的結構。絕不複製別的產品的品牌、專有文字、影像或精確版面。

把參考當證據，不是模板。參考不可用時，記錄假設並對照產品既有設計系統驗證結果。

### 避免 AI 美學

AI 生成的 UI 有可辨識模式。全部避免：

| AI 預設 | 為什麼是問題 | Production 品質 |
|---------|-------------|----------------|
| 紫色/靛藍一切 | 模型預設視覺「安全」調色盤，讓每個 app 看起來一樣 | 用專案實際調色盤 |
| 過度漸層 | 漸層加視覺雜訊且和多數設計系統衝突 | 扁平或微妙漸層匹配設計系統 |
| 全圓角（rounded-2xl） | 最大圓角訊號「友善」但忽略真實設計的圓角層級 | 一致的設計系統 border-radius |
| 通用 hero 區 | 範本驅動版面，和實際內容或使用者需求無關 | 內容優先版面 |
| Lorem ipsum 式文案 | 佔位文字藏起版面問題（長度、換行、溢出），真實內容才會暴露 | 真實感佔位內容 |
| 到處過大 padding | 均等慷慨 padding 摧毀視覺層級並浪費螢幕 | 一致間距刻度 |
| 標準卡片網格 | 均勻網格是忽略資訊優先級和掃描模式的版面捷徑 | 目的驅動版面 |
| 陰影重設計 | 層疊陰影加深度競爭內容並在低階裝置拖慢渲染 | 微妙或無陰影，除非設計系統指定 |

### 間距和版面

用一致間距刻度。不要發明值：

```css
/* Use the scale: 0.25rem increments (or whatever the project uses) */
/* Good */  padding: 1rem;      /* 16px */
/* Good */  gap: 0.75rem;       /* 12px */
/* Bad */   padding: 13px;      /* Not on any scale */
/* Bad */   margin-top: 2.3rem; /* Not on any scale */
```

### 排版

尊重字級層級：

```
h1 → Page title (one per page)
h2 → Section title
h3 → Subsection title
body → Default text
small → Secondary/helper text
```

不要跳標題層級。不要用標題樣式做非標題內容。

### 顏色

- 用語義色彩 tokens：`text-primary`、`bg-surface`、`border-default`——不是原始 hex 值
- 確保足夠對比（一般文字 4.5:1、大字 3:1）
- 不要只靠顏色傳達資訊（也用圖示、文字或模式）

## 無障礙（WCAG 2.1 AA）

每個元件必須達到這些標準：

Menu、dialog、tab、listbox 和 combobox 遵循 [WAI-ARIA APG pattern](https://www.w3.org/WAI/ARIA/apg/patterns/) 精確。

### 鍵盤導航

```tsx
// Every interactive element must be keyboard accessible
<button onClick={handleClick}>Click me</button>        // ✓ Focusable by default
<div onClick={handleClick}>Click me</div>               // ✗ Not focusable
<div role="button" tabIndex={0} onClick={handleClick}    // ✓ But prefer <button>
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  Click me
</div>
```

### ARIA 標籤

```tsx
// Label interactive elements that lack visible text
<button aria-label="Close dialog"><XIcon /></button>

// Label form inputs
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// Or use aria-label when no visible label exists
<input aria-label="Search tasks" type="search" />
```

### 焦點管理

```tsx
// Move focus when content changes
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  // Trap focus inside dialog when open
  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>Close</button>
      {/* dialog content */}
    </dialog>
  );
}
```

### 有意義的空和錯誤狀態

```tsx
// Don't show blank screens
function TaskList({ tasks, onCreateTask }: { tasks: Task[]; onCreateTask: () => void }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">No tasks</h3>
        <p className="mt-1 text-sm text-muted">Get started by creating a new task.</p>
        <Button className="mt-4" onClick={onCreateTask}>Create Task</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## 響應式設計

先設計 mobile，再擴充：

```tsx
// Tailwind: mobile-first responsive
<div className="
  grid grid-cols-1      /* Mobile: single column */
  sm:grid-cols-2        /* Small: 2 columns */
  lg:grid-cols-3        /* Large: 3 columns */
  gap-4
">
```

在這些 breakpoint 測試：320px、768px、1024px、1440px。

## 載入和過渡

```tsx
// Skeleton loading (not spinners for content)
function TaskListSkeleton() {
  return (
    <div className="space-y-3" role="status" aria-busy="true" aria-label="Loading tasks">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// Optimistic updates for perceived speed
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      queryClient.setQueryData(['tasks'], (old: Task[]) =>
        old.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
    // Refetch once it settles: onMutate cancelled any fetch in flight, and
    // the server's copy, not the guess, is what the list should end up showing
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
  });
}
```

## 常見自我合理化

| 自我合理化 | 現實 |
|------------|------|
| 「無障礙是加分項」 | 它在多個司法管轄區是法律要求，也是工程品質標準。 |
| 「響應式之後再弄」 | 補做響應式設計比從一開始建難 3 倍。 |
| 「設計還沒定，先跳過樣式」 | 用設計系統預設。無樣式 UI 給審查者破壞第一印象。 |
| 「只是原型」 | 原型變成正式程式碼。把地基建對。 |
| 「AI 美學先用著」 | 它訊號低品質。從一開始就用專案實際設計系統。 |

## 警訊

- 超過 200 行的元件（拆開）
- 內聯樣式或任意像素值
- 缺錯誤狀態、載入狀態或空狀態
- 沒測試鍵盤導航
- 顏色是狀態唯一指標（紅/綠沒有文字或圖示）
- 通用「AI 感」（紫色漸層、超大卡片、標準版面）

## 驗證

建 UI 後，用專案自己的工具能查的都查，其他對照這個清單審。不要為了驗證加依賴或裝工具鏈；說明你跑不了哪些檢查。

- [ ] 元件渲染無 console 錯誤
- [ ] 所有互動元素鍵盤可達（Tab 遍歷頁面）
- [ ] 螢幕閱讀器能傳達頁面內容和結構
- [ ] 響應式：320px、768px、1024px、1440px 可用
- [ ] 適用時處理載入、空、錯誤、成功和權限狀態
- [ ] 遵循專案設計系統（間距、顏色、排版）
- [ ] 渲染結果通過最終 UI 專屬 finish-gate 審查
- [ ] DevTools 或 axe-core 沒有無障礙警告

> 改編自 addyosmani/agent-skills 的 frontend-ui-engineering skill（MIT License）。無障礙細節清單見上游 `references/shared/accessibility-checklist.md`。
