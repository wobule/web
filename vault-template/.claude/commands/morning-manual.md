---
description: 晨間手冊 — 挑戰一個我抱持但證據薄弱的信念
---

晨間手冊。流程:

1. 用 Bash `date +%Y-%m-%d` 取得今日日期(下稱 `{今日}`)
2. 掃 `wiki/concepts/` 與 `wiki/entities/`,根據 frontmatter 找出**值得今天挑戰的信念**:
   - `confidence: high` 但 `sources: 1` 或 `2`(立場強但資料薄)
   - `last_challenged` 缺失,或距今超過 30 天
   - 被多個 journal/thinking 條目引用(代表我常掛在嘴邊)
3. 從候選中挑一個,用 1–2 句告訴我**為什麼挑這個**
4. 進入**蘇格拉底式對話**:
   - 一次一個問題,等我回答再追問
   - 順序大致是:這個信念依據什麼? → 有沒有反例? → 最近有沒有新證據(我或 raw-sources/ 裡)? → 如果證據改變,我會改變想法嗎?需要什麼程度的證據?
   - 不要嘗試說服我,目的是檢驗,不是改變
   - 4–8 輪後收尾
5. 結束處理:
   - **若信念被強化**:在該頁加 `last_challenged: {今日}`,可選地在內容區段加「{今日} 挑戰結果:強化,...」
   - **若信念被動搖**:
     - 在該頁新增「## 反證 / 張力」段落,記錄今天浮現的反證
     - 把 `confidence` 下調(high→medium 或 medium→low)
     - 加 `last_challenged: {今日}`
   - **不論結果**:把整段對話寫到 `thinking/{今日}.md`,frontmatter 含 `type: thinking`、`belief: [[concepts/或entities/被挑戰的頁面]]`、`outcome: reinforced | shaken | undecided`
6. 在 `log.md` 追加 `## [{今日}] morning-manual | <被挑戰的信念名> · <結果>`
7. 結束告訴我:挑戰結果、動了哪些檔。

**不要**直接刪除我的信念內容。修訂用 `> 修訂 [{今日}]:...` 區塊保留歷史。
