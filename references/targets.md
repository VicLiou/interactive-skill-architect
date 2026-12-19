# 目標工具對照表 (Target Tools)

# 建立模式 Phase 3 Step 5：使用者指定目標工具時載入本檔。
# 核心產物（SKILL.md＋references/assets/scripts）各工具通用；本檔只處理「放哪裡」與「工具專屬附加檔」。

> **查證日期：2026-12**。各工具的路徑與格式會變動；寫檔前必須把將使用的路徑展示給使用者確認，使用者的說法優先於本表。

## 安裝位置

| 工具 | 個人層級（所有專案） | 專案層級（隨 repo） |
|---|---|---|
| Claude Code | `~/.claude/skills/<skill-name>/` | `.claude/skills/<skill-name>/` |
| OpenAI Codex | `~/.codex/skills/<skill-name>/` | `.codex/skills/<skill-name>/` |
| Gemini CLI | `~/.gemini/skills/<skill-name>/` | `.gemini/skills/<skill-name>/`，或通用別名 `.agents/skills/<skill-name>/` |

- `~` 為使用者家目錄（Windows 為 `%USERPROFILE%`）。
- **多工具共用**：維護一份來源資料夾，再複製或連結到各工具的位置。禁止在各工具位置分別修改，因為內容會漂移、之後無法判斷哪一份才是最新。
- **本表未收錄的工具**：禁止猜測路徑。請使用者提供該工具文件所寫的 skills 位置，或先寫到使用者指定的一般資料夾。

## 工具專屬附加檔（僅在使用者明確要求時建立）

- **Codex `agents/openai.yaml`（選用）**：提供介面用的中繼資料（`display_name`、`short_description`、`default_prompt`）與呼叫政策（`policy.allow_implicit_invocation: false` 表示只能以 `$skill-name` 明確呼叫，不自動觸發）。建立前先向使用者確認各欄位值；欄位細節以 Codex 官方文件為準。
- 其他工具目前沒有必要的專屬檔。

<!-- 🔄 持續迭代提醒：工具新增、路徑或格式變動時，請更新本表與查證日期。 -->
