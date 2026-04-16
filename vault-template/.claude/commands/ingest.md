---
description: 把新資料從 raw-sources/ 或 clippings/ 編譯進 wiki
argument-hint: <檔名或路徑>
---

我剛放了新資料。檔案可能在 `raw-sources/$ARGUMENTS` 或 `clippings/$ARGUMENTS`。
若 $ARGUMENTS 為空,請列出 `raw-sources/` 和 `clippings/` 內最近修改的檔案請我選。

請依 `CLAUDE.md` 的工作流處理:

1. **讀取**該資料(必要時用 Bash `date +%Y-%m-%d` 取得今日日期)
2. **討論**:用 2–4 句告訴我你抓到的關鍵收獲,問我有沒有特別想強調的角度
3. **寫總結頁**到 `wiki/summaries/{今日日期}-{slug}.md`,frontmatter 含 type/tags/sources/last_updated/confidence
4. **掃 wiki/entities/ 與 wiki/concepts/**,對該資料涉及的條目:
   - 已存在 → 修訂、增補、新增交叉引用(用 `> 修訂 [今日]:...` 區塊保留歷史)
   - 不存在 → 列出來給我確認哪些值得獨立成頁,我點頭後再建
5. **標矛盾**:如果新資料和既有 wiki 內容衝突,**雙方都保留**並明確標示
6. **更新 `index.md`**:把新建/更新的條目按 type 分區、依日期重新排序
7. **追加 `log.md`**:`## [今日日期] ingest | <資料標題>` + 動到的檔案清單
8. **回報**:列出你新建、修改的所有檔案;標出需要我決定的事項

注意:不要動 `raw-sources/` 或 `clippings/` 內的檔案;不要 `git commit`。
