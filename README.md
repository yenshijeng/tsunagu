# Tsunagu（つなぐ）：想見你的寫卡 MCP

讓 Claude 這類 AI 幫你寫「[想見你](https://play.aitai.online)」的角色卡與世界書：從零寫卡、從 LunaTalk 或 SillyTavern 搬卡、換封面頭像、試玩、送審。

這個倉庫只放**連線說明、Claude 外掛設定與寫卡技能**，沒有任何金鑰，也沒有網站的程式。

- MCP 網址：`https://play.aitai.online/api/mcp`
- AI 只能動**你自己的**作品；新建與匯入的卡一律是私人的。
- 公開要經過送審：AI 只能在問過你之後送審，通過才會上廣場。刪除只能在網站上操作。

## 五分鐘連上

先在網站註冊並**驗證信箱**（沒驗證只能讀，不能建卡或匯入）。

### 方法一：登入連線（建議，不用複製權杖）

**Claude 網頁版、桌面版、手機**

1. 打開 Claude 的「設定 → 連接器」，按「新增自訂連接器」。
2. 名稱填 `Tsunagu`，網址填 `https://play.aitai.online/api/mcp`，其他留空，按新增。
3. 按「連線」，會跳到想見你的同意頁（沒登入會先要你登入）。
4. 勾選權限：讀取（必選）、修改、試玩；選作品範圍（全部作品，或只限選定的作品）。按「同意並連線」。
5. 回到 Claude，開一個新對話，在工具選單打開 Tsunagu，跟它說：「呼叫 whoami」。看到你的帳號名稱就成功了。

手機 App 用的是同一個連接器：在網頁版加好之後，手機上就會出現。

**Claude Code（命令列）**

```
claude mcp add --transport http tsunagu https://play.aitai.online/api/mcp
```

進 `claude` 之後輸入 `/mcp`，選 tsunagu 按「Authenticate」，瀏覽器會開同意頁，同意後回來就能用。

> 登入連線目前依網站設定開放，可能只限部分帳號。同意頁顯示「目前沒有開放 AI 連線」或「只開放給部分作者」時，請改用方法二。

### 方法二：個人存取權杖（所有支援 MCP 的工具都能用）

1. 網站「我的 → AI 建卡連結」：填名稱、勾權限、選作品範圍與期限（7／30／90 天），按建立。
2. **權杖只顯示一次**，馬上複製。它等於你作品的修改權：不要貼進聊天、截圖或公開的地方，外流就到同一頁撤銷再建新的。
3. 把權杖放進你的工具：

**Claude Code**

```
claude mcp add --transport http tsunagu https://play.aitai.online/api/mcp --header "Authorization: Bearer <權杖>"
```

**Claude Desktop（用 mcp-remote 橋接）**：設定 → 開發者 → 編輯設定檔，在 `claude_desktop_config.json` 最外層加：

```json
"mcpServers": {
  "tsunagu": {
    "command": "npx",
    "args": ["-y", "mcp-remote", "https://play.aitai.online/api/mcp", "--header", "Authorization:${TSUNAGU_AUTH}"],
    "env": {
      "NODE_OPTIONS": "--use-system-ca",
      "TSUNAGU_AUTH": "Bearer <權杖>"
    }
  }
}
```

- `--header` 冒號後面不能有空格，空格放在 `env` 的值裡（Windows 版會把參數裡的空格弄壞）。
- 需要先裝 [Node.js](https://nodejs.org/)。防毒軟體會檢查 HTTPS 的電腦，`NODE_OPTIONS=--use-system-ca` 讓 Node 用系統憑證，不要關閉憑證驗證。
- 改完要完全結束 Claude Desktop（系統匣圖示也要退出）再打開。

**其他工具**（Cursor、VS Code、ChatGPT 開發者模式等）：新增一個「Streamable HTTP」類型的 MCP 伺服器，網址同上，加標頭 `Authorization: Bearer <權杖>`。支援 MCP 登入的工具也可以不帶權杖，直接走方法一的同意頁。

## 裝寫卡技能（Claude Code）

技能教 AI 這個平台的欄位、上限、面板寫法與從 LunaTalk 搬卡的步驟，寫出來的卡比較不會被退件。

```
/plugin marketplace add yenshijeng/tsunagu
/plugin install tsunagu@tsunagu
```

裝好後 MCP 連線（方法一的網址）和技能 `tsunagu-card-writer` 會一起出現。Claude 網頁版或桌面版可以到「設定 → 功能 → 技能」上傳 [`skills/tsunagu-card-writer`](skills/tsunagu-card-writer) 資料夾（壓成 zip）。

## 可以叫 AI 做的事

| 想做的事 | 跟 AI 這樣說 |
| --- | --- |
| 確認連上 | 「呼叫 whoami」 |
| 從零寫一張卡 | 「幫我寫一張……的角色卡，先給我大綱，確認後再建」 |
| 從 LunaTalk 搬卡 | 「把我 LunaTalk 的《卡名》搬到想見你」（兩邊的 MCP 都要連上） |
| 匯入 SillyTavern 卡 | 把 JSON 或 PNG 檔給 AI：「用 import_card 匯入」 |
| 把 LunaTalk 的圖搬進圖庫 | 「把這張卡內文的 LunaTalk 圖片搬進我的圖庫，直接用網址，不要自己下載」 |
| 換封面、頭像 | 「把這張圖設成《卡名》的封面」 |
| 試玩 | 「跟這張卡試玩五輪，告訴我哪裡不自然」（AI 會先列出線路與大約點數讓你選，試玩扣你的點數，平台出一半） |
| 送審 | 「檢查《卡名》還缺什麼，沒問題就送審」（AI 會先問你） |

AI 每次修改前都會自動存快照，改壞了可以到網站「修改紀錄」頁還原。

## 工具一覽

| 類別 | 工具 |
| --- | --- |
| 讀取 | `whoami`、`get_format_guide`、`list_cards`、`get_card`、`list_worldbooks`、`get_worldbook`、`search_entries`、`get_entry`、`list_revisions`、`get_card_panel`、`list_gallery` |
| 修改（需修改權限） | `import_card`、`create_card`、`update_card`、`update_card_layout`、`set_card_images`、`upload_gallery_image`、`set_card_worldbooks`、`create_worldbook`、`update_worldbook`、`upsert_entries`、`batch_entries`、`set_card_panel`、`remove_card_panel`、`upload_panel_asset`、`delete_panel_asset`、`restore_revision`、`submit_for_review` |
| 檢查與預覽（不寫入） | `validate_card`、`preview_display`、`preview_prompt` |
| 試玩（需試玩權限） | `test_chat_lines`、`test_chat_start`、`test_chat_send` |

欄位、上限與寫法以 `get_format_guide` 回傳的為準（數字跟著網站更新）。

## 常見問題

- **工具回 `SCOPE`**：權杖或連線沒有這項權限。到「AI 建卡連結」撤銷，再建一個勾了該權限的。
- **防毒軟體擋下 AI 的指令**：AI 自己寫腳本處理圖片時，那種寫法常被防毒軟體誤判。不用關防毒，跟 AI 說「圖片直接給 Tsunagu 網址，不要自己下載轉檔」。
- **工具回 `CONFLICT`**：你在網站上改過這張卡。叫 AI 重新讀取再改。
- **回 401 或連不上**：權杖過期或被撤銷；登入連線 30 天沒用也會失效，重新連線即可。
- **試玩回 `UNAVAILABLE`**：真人玩家優先，或線路暫時失敗；不扣點，等一下再試。每個權杖每天 30 輪。
- **試玩回 `LINE_REQUIRED`**：還沒選線路。叫 AI 用 `test_chat_lines` 列出來給你選。
- **想斷開 AI**：「我的 → AI 建卡連結」撤銷那一筆，立刻失效。

## 授權

隱私權政策：<https://play.aitai.online/privacy>

[MIT](LICENSE)。這個授權只涵蓋本倉庫的說明與技能文字，不包含想見你網站本身。
