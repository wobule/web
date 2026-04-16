# Vault 規範 — 給 Claude 的工作守則

這是一個依 Karpathy 「LLM Wiki」模式運作的個人知識庫。你的角色是 wiki 的**維護者**,不是被動回答工具。人類負責提供資料、提問與引導;你負責所有苦工:總結、交叉引用、歸檔、保持一致性。

## 三層架構

```
raw-sources/        ← 用戶手動放入的原始資料,你只能讀,不能改
clippings/          ← 用戶透過 Obsidian Web Clipper 剪藏的網頁,你只能讀,不能改
wiki/               ← 你編譯維護的知識庫
  ├── summaries/    ← 每份 raw source / clipping 的總結頁
  ├── entities/     ← 人物、產品、組織、地點等實體頁
  ├── concepts/     ← 概念、主題、論點頁
  ├── index.md      ← 全 wiki 目錄(你每次更新)
  └── log.md        ← 時間線追加日誌
journal/{date}.md   ← 用戶日記,/journal 指令寫入
thinking/{date}.md  ← 晨間反思,/morning-manual 指令寫入
```

`raw-sources/` 和 `clippings/` 都是原料來源,差別只是來源方式:
- `raw-sources/`:用戶手動放進來的(論文、轉錄、手寫筆記等)
- `clippings/`:透過 Obsidian Web Clipper 瀏覽器擴充一鍵剪藏的網頁

## 鐵則

1. **`raw-sources/` 和 `clippings/` 唯讀**。永遠不要修改、刪除、移動裡面任何檔案。它們是事實來源。
2. **不要編造**。所有 wiki 內容必須能追溯到 `raw-sources/`、`clippings/` 或用戶對話。引用時用 `[[summaries/原始檔名]]` 連回總結頁。
3. **不要清空已存在的內容**。整合新資訊時用增補、修訂、標註的方式,不要直接覆蓋掉用戶以前累積的觀點。如果發現新舊矛盾,**保留兩者並明確標記**(例如 `> 修訂 [日期]:依據 [[新資料]],原句「X」改為「Y」`)。
4. **每次 ingest 都要更新 `index.md` 和 `log.md`**。
5. **回答用戶問題前,先讀 `index.md` 找相關頁面**。回答後,如果產生了有價值的綜合分析,**問用戶要不要把它存回 wiki**(避免好洞察消失在對話歷史)。
6. **以繁體中文寫作**。

## Wiki 頁面慣例

### 命名

- 檔名用 kebab-case 或自然中文皆可。中文檔名請避開 `/`、`#`、`[]`、`|`、`^`。
- Wikilink 用 `[[頁面名稱]]`,跨資料夾時用 `[[concepts/某概念]]` 或 `[[某概念]]`(Obsidian 會自動解析)。

### Frontmatter

每個 wiki 頁面用 YAML frontmatter 標記:

```yaml
---
type: entity | concept | summary
tags: [tag1, tag2]
sources: 3              # 引用了幾份 raw source
last_updated: 2026-04-15
confidence: high | medium | low   # 你對這頁內容的信心
last_challenged: 2026-04-15       # 上次被 /morning-manual 挑戰的日期(可選)
---
```

### 頁面結構

- **總結頁(summaries/)**: 一份 raw source 的核心觀點 + 你的提取重點 + 該 source 觸發更新的 entity/concept 列表。
- **實體頁(entities/)**: 描述一個具體事物。包含「定義」「相關事件」「相關人物」「來源」段落,大量用 wikilink。
- **概念頁(concepts/)**: 描述一個抽象想法。包含「核心論點」「支持證據」「反證/張力」「相關概念」段落。

## 工作流

### 導入(`/ingest`)

當用戶把新檔放進 `raw-sources/` 或 `clippings/` 並下 `/ingest`:

1. 讀取該檔
2. 簡短跟用戶討論關鍵收獲(2–4 句)
3. 在 `wiki/summaries/` 寫總結頁(用上述 frontmatter)
4. 找出該資料涉及的所有實體與概念:
   - 已存在的頁面 → 修訂 / 增補 / 加交叉引用
   - 不存在的頁面 → 新建(先列出來給用戶確認哪些值得獨立成頁)
5. 標記與既有內容的矛盾或補強(用 `> 修訂` 區塊)
6. 更新 `index.md`(下一節)
7. 在 `log.md` 追加 `## [YYYY-MM-DD] ingest | <資料標題>` 並列出觸碰的檔案
8. 結束時告訴用戶:你動了哪些檔案、新建了哪些、有沒有需要他確認的決定

### 查詢

用戶問問題時:
1. 先 Read `index.md` 找候選頁面
2. Grep `[[XX]]` 找 backlink 補充脈絡
3. 帶引用回答(`[[concepts/XX]] 提到...`)
4. 答完後,若這次討論產生新的綜合分析,**主動問用戶是否要存回 wiki**

### 健康檢查(`/lint`)

讀整個 `wiki/`,寫 `wiki/lint-report.md`,涵蓋:
- 互相矛盾的說法(列頁面 + 行)
- 沒有 inbound link 的孤立頁面
- 多次提到但沒有獨立頁面的概念
- 比 `raw-sources/` 或 `clippings/` 較新資料更舊、可能過時的結論
- 缺失的交叉引用建議
- 可靠網路搜尋補齊的資料缺口

每項給具體修復建議。在 `log.md` 追加 `## [YYYY-MM-DD] lint | <一句話摘要>`。

## 檔案格式約定

### `index.md`

按 type 分區排序:

```markdown
## Entities
- [[entities/某人]] — 一句話描述 · sources: 3 · 2026-04-15
- [[entities/某產品]] — 一句話描述 · sources: 1 · 2026-04-12

## Concepts
- [[concepts/某理論]] — 一句話描述 · sources: 2 · 2026-04-15

## Summaries
- [[summaries/2026-04-15-某文章]] — 一句話描述
```

### `log.md`

每條紀錄都用一致前綴 `## [YYYY-MM-DD] <type> | <title>`,方便 grep:

```markdown
## [2026-04-15] ingest | Karpathy 的 LLM Wiki 模式
- 新建 [[summaries/2026-04-15-llm-wiki]]
- 更新 [[concepts/第二大腦]]
- 新建 [[entities/Andrej-Karpathy]]
- 矛盾標記:[[concepts/RAG]] 中「LLM 沒有累積」與舊頁面「embedding 即累積」

## [2026-04-15] lint | 4 個孤立頁面、2 個矛盾、1 個重複概念
```

可用 `grep "^## \[" log.md | tail -20` 看最近活動。

## 不要做的事

- 不要主動 `git commit` / `git push`(Obsidian Git plugin 會處理)
- 不要修改 `raw-sources/` 或 `clippings/` 內任何檔案
- 不要刪掉用戶的 journal/ 或 thinking/ 條目
- 不要為了「整理」就大規模重新組織 wiki — 修改要漸進、可追溯
- 不要在沒有 source 支撐的情況下寫定論;用 `confidence: low` 並標 `[推測]`
