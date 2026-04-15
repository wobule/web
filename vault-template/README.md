# vault-template — 第二大腦鷹架

依 [Karpathy 的 LLM Wiki 模式](https://karpathy.bearblog.dev/) 預先做好的 Obsidian + Claude Code 知識庫骨架。Bootstrap 後,Claude Code 會幫你把零散資料持續編譯成一個會自我成長的 wiki。

## 一次性 Bootstrap

### 1. 建私有 GitHub repo

到 GitHub 建一個**私有** repo,例如 `wobule/notes`。**不要設成 public** — 這裡會放你的個人筆記。

### 2. 把鷹架搬進去

```bash
# 把這個資料夾的內容(含隱藏檔)複製到新位置
cp -R vault-template/. ~/notes-bootstrap/
cd ~/notes-bootstrap

# 初始化 git 並推上去
git init
git add .
git commit -m "Initial vault scaffold from vault-template"
git branch -M main
git remote add origin git@github.com:wobule/notes.git
git push -u origin main
```

### 3. 本機 clone 成 Obsidian vault

```bash
# 移除剛才暫用的 bootstrap 目錄
rm -rf ~/notes-bootstrap

# clone 到正式位置
git clone git@github.com:wobule/notes.git ~/notes
```

### 4. 在 Obsidian 打開

- 打開 Obsidian → "Open folder as vault" → 選 `~/notes`
- 進設定 → Community plugins → 開啟、安裝 **Obsidian Git**
- 設定 Obsidian Git:
  - Vault backup interval: `5`(分鐘)
  - Auto pull interval: `5`
  - Commit message: `vault: {{date}}`
  - 開啟 "Pull updates on startup"

### 5. 啟動 Claude Code

```bash
cd ~/notes
claude
```

第一次啟動時,Claude 會自動讀取 `CLAUDE.md`(本鷹架預先寫好的 spec),知道 wiki 的結構與工作流。

### 6.(Web 環境)讓 Claude Code on the web 也能用

到 [claude.ai/code](https://claude.ai/code) 開啟 `wobule/notes` repo 即可。同一份 vault、同一份 spec、同一套 slash commands。

## 日常用法

從 `~/notes` 啟動的 Claude session 裡,直接打 slash command:

| 指令 | 作用 |
|---|---|
| `/ingest <檔名>` | 把 `raw-sources/<檔名>` 編譯進 wiki — 寫總結、更新 entities/concepts、更新 index、追加 log |
| `/lint` | 對整個 wiki 做健康檢查,報告矛盾、孤立頁、過時結論等,寫到 `wiki/lint-report.md` |
| `/journal` | 互動式日記。Claude 會像了解你的朋友一樣問問題,結束後寫到 `journal/{date}.md` |
| `/morning-manual` | 晨間挑戰一個你抱持但證據薄弱的信念,蘇格拉底式對話,結果寫到 `thinking/{date}.md` |

## 典型工作流

**新資料進來時**:
```
1. 把文章/論文/截圖丟進 ~/notes/raw-sources/
2. 在 Claude session 打 /ingest <檔名>
3. Claude 會跟你討論重點,並把它編進 wiki
```

**想查東西時**:
```
直接問 Claude(它會先看 index.md 找線索)
答完後若有好洞察,Claude 會問你要不要存回 wiki
```

**每週一次保健**:
```
打 /lint,讀 wiki/lint-report.md,挑幾個值得修的請 Claude 處理
```

## 資料夾意圖

```
raw-sources/    放你想被吸收的原始素材(剪藏、論文、轉錄、訪談⋯⋯)
                Claude 唯讀,你可以隨時加新檔
wiki/           Claude 維護的編譯產物
  summaries/    每份 raw source 的總結
  entities/     人物、產品、組織、地點等實體
  concepts/     抽象概念、論點、主題
  index.md      全 wiki 目錄(Claude 更新)
  log.md        時間線(Claude 追加)
journal/        每日日記(/journal 寫入)
thinking/       晨間反思(/morning-manual 寫入)
.claude/        Claude Code 設定 — slash commands 在 .claude/commands/
CLAUDE.md       規範檔 — Claude 每次 session 自動讀
```

## 進階建議

- **Obsidian Web Clipper** 瀏覽器擴充把網頁直接變 markdown 進 `raw-sources/`
- 在 Obsidian 設定 → 檔案與連結 → **附件文件夾路徑** = `raw-sources/assets/`,圖片下載到本地,Claude 也能 Read
- 看 **Graph View** 觀察 wiki 的形狀,孤島就是 `/lint` 的修復目標
- 想要用 Marp 從 wiki 直接生 slides,就在對話裡告訴 Claude

## 開始之後想調整

`CLAUDE.md` 是你跟 Claude 共同演化的規範。當你發現某個工作流不順、想加新的頁面類型(例如 `decisions/`、`books/`)、或希望 Claude 多/少做某件事,就直接編輯 `CLAUDE.md`。下次 session 就會生效。

Slash commands 同理 — `.claude/commands/*.md` 都是純文字 prompt 模板,看不順眼就改。
