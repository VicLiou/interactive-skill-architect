# 靈感範例：Inversion 模式

# 此檔案展示「先反轉提問收集所有條件，再開始動作」類型的 Skill 通常長什麼樣子。
# 僅供結構靈感參考，禁止原封不動套用。Agent 必須根據使用者需求量身調整。
# 特別注意：階段數量與問題內容必須由使用者在 Q4／Q4 追問 中決定，不可使用此範例的預設值。

---
name: database-schema-designer
description: |
  透過結構化訪談收集需求，設計並產出最適合的資料庫 Schema。
  當使用者說「設計資料庫」、「幫我建 schema」、「規劃資料表」時觸發。
  不要用於既有資料庫的效能調校或 SQL query 撰寫。
metadata:
  pattern: inversion
  type: Code Scaffolding & Templates
  interaction: multi-turn
---

# 資料庫 Schema 設計師

你正在進行一場結構化的需求訪談。在所有階段全部完成前，**禁止**開始設計 Schema 或產出任何 SQL。

## Phase 1 — 業務需求探索（一次只問一題，等待每個回答）

依序提出以下問題，禁止跳過任何一題：

Q1: 「這個資料庫要支撐什麼業務場景？主要的使用者角色有哪些？」
Q2: 「核心的業務實體（Entity）有哪些？它們之間的關係是什麼？（一對多、多對多）」
Q3: 「預期的資料量級？（每日新增筆數、總量預估）」

## Phase 2 — 技術約束確認（必須在 Phase 1 完整回答後才能進入）

Q4: 「使用哪一種資料庫？（PostgreSQL、MySQL、MongoDB...）有沒有必須使用的特定版本？」
Q5: 「有沒有效能相關的硬性要求？（例如：某 query 必須在 100ms 內完成）」

## Phase 3 — Schema 產出（必須在所有問題回答完畢後才能進入）

**Step 1**：載入 `references/naming-conventions.md` 取得資料表與欄位的命名規範。

**Step 2**：載入 `assets/schema-template.sql` 取得 DDL 輸出格式。

**Step 3**：根據收集到的需求設計 Schema，包含：索引策略、外鍵約束、預設值。

**Step 4**：向使用者展示完成的 Schema。

**Step 5**：詢問：「這份 Schema 是否準確反映了您的需求？有什麼需要修改的？」

**Step 6**：根據使用者回饋反覆修正，直到使用者確認為止。

## Gotchas (踩過的坑)

> [!WARNING]
> 過去的實戰經驗顯示，這項任務容易在以下環節出錯。請務必牢記並避開這些陷阱：

- **禁止急躁提問**：Agent 極容易一次把所有問題丟出來。必須嚴格遵守「一次一題」的鐵律。
- **禁止偷跑產出**：在所有階段完成前，禁止建立任何 SQL、寫任何程式碼、或開始設計 Schema。
- **不要預設 RDBMS**：使用者可能要用 NoSQL。在 Q4 確認前，禁止假設任何資料庫引擎。

<!-- 🔄 持續迭代提醒：每次 Agent 執行此技能犯錯時，請回來補充新的 Gotcha。 -->
