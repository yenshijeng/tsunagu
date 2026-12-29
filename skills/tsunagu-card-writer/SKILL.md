---
name: tsunagu-card-writer
description: Use when writing, importing, migrating from LunaTalk or SillyTavern, editing, play-testing, or submitting a role card or worldbook on 想見你 (aitai, play.aitai.online) through the Tsunagu MCP tools.
---

# Tsunagu 寫卡技能

給連上 Tsunagu（想見你的寫卡 MCP，`https://play.aitai.online/api/mcp`）的 AI 用。用繁體中文和作者溝通。

## 一開始

1. 呼叫 `whoami`：確認帳號、權限（read／write／test）、作品範圍、今天剩幾輪試玩。缺權限就請作者到「我的 → AI 建卡連結」重新建立，不要硬試。
2. 呼叫 `get_format_guide`（可帶 topic：fields、layout、state、components、panel、lunatalk_mapping）。**欄位上限、可選分類、圖片白名單一律以它回傳的為準**，下面寫的數字只是方便估計。

## 不能違反的規矩

- 只碰作者自己的作品。新建與匯入的卡一律私人，`visibility` 不能改。
- 修改既有作品一律帶讀取時拿到的 `updatedAt`（`expectedUpdatedAt`）。回 `CONFLICT` 就重新讀取、重新套用修改，不要拿舊資料覆蓋。
- **送審前一定先問作者**，作者明確同意後才呼叫 `submit_for_review`（必須帶 `authorConfirmed: true`）。送審不等於公開，通過才上廣場。
- 已公開的卡被修改，會重新審核；分級只升不降（私人卡例外）。告訴作者這些後果再改。
- 不要叫作者把權杖貼進對話。刪除卡片、改公開範圍只能在網站上做。
- 卡片 HTML 不執行 JavaScript；需要程式的玩法放進互動面板（`set_card_panel`）。

## 選路線

| 作者要的 | 讀哪份 |
| --- | --- |
| 從零寫一張卡 | 本檔「從零寫卡」＋ [references/fields.md](references/fields.md) |
| 從 LunaTalk 搬卡 | [references/lunatalk-migration.md](references/lunatalk-migration.md) |
| SillyTavern 的 JSON／PNG | 直接 `import_card`（`content` 或 `pngBase64`），再照「送審前檢查」補齊 |
| 版面規則、狀態、互動面板 | [references/layout-and-panel.md](references/layout-and-panel.md) |
| 準備送審 | [references/submit-checklist.md](references/submit-checklist.md) |

## 從零寫卡

1. 先和作者對齊：角色是誰、玩家扮演誰、第一個場景、玩法（陪伴、劇情、RPG、模擬…）、受眾（不限／男性向／女性向）、分級。給大綱，作者點頭再建。
2. `create_card` 建私人卡：至少 `name`、`summary`、`description`（主要設定）、`firstMessage`（開場白），再補 `personality`、`scenario`、`systemPrompt`、`outputContract`、`starterReplies`（開場預設行動建議）、`tags`、`categories`（題材至少選一個，名稱照 `get_format_guide` 列的）。
3. 設定多、需要關鍵字觸發的知識放世界書：`create_worldbook` → `upsert_entries` → `set_card_worldbooks` 綁上卡（一張卡最多 10 本）。
4. 有數值或面板時：`update_card_layout` 設 `stateSchema`／`initialState`／`layoutRules`，必要時 `set_card_panel`。
5. `validate_card` 檢查、`preview_display` 看開場白與一段 AI 回覆的顯示、`preview_prompt` 看實際組出的提示。
6. 有試玩權限就試玩幾輪。**試玩扣作者的點數，平台出一半**（每個帳號每天前 30 輪；列出的點數就是作者要付的）：先 `test_chat_lines` 列出線路、大約點數與作者的餘額，由作者決定用哪條（不要自己替作者選），再帶 `lineId` 呼叫 `test_chat_start`，接著 `test_chat_send`。玩完告訴作者花了幾點（`points.charged` 加總）。看角色有沒有走鐘、狀態有沒有更新，回報給作者再修。
7. 封面與頭像：作者給的圖用 `set_card_images`（base64 檔或 objects.lunatalk.ai 網址）。圖片會轉成 WebP、拿掉拍攝資訊。
8. 開場白、世界書、HTML 卡裡的圖：用 `upload_gallery_image` 存進作者圖庫，拿回傳的網址貼進內容。LunaTalk 的圖直接把網址整批放進 `urls`，由網站下載與轉檔；**不要自己下載、轉檔，也不要寫腳本包 base64**（會被防毒軟體擋下）。

## 寫得好的重點

- 開場白要讓玩家知道「現在發生什麼、我可以做什麼」，結尾留一個能接的動作，不要替玩家決定感受或行動。
- `description` 寫角色的欲望、矛盾、說話方式和與玩家的關係張力，少寫流水帳履歷。
- `outputContract` 寫每輪回覆的格式（長度、旁白與對白的寫法、狀態輸出），比在 systemPrompt 堆形容詞有效。
- 世界書條目一條講一件事，關鍵字用玩家真的會打的詞；常駐（constant）的條目越少越好，會吃上下文。
- 文字一律繁體中文、台灣用語，除非作者另有指定。

## 錯誤代碼

工具錯誤是 JSON `{ code, message, field? }`：

- `SCOPE`：權杖沒有這項權限 → 請作者重建權杖或重新連線。
- `NOT_FOUND`：不是作者的作品或不在範圍內。
- `CONFLICT`：被改過 → 重新讀取。
- `INVALID`：照 `field` 和 `message` 修正。
- `LINE_REQUIRED`：還沒選試玩線路 → 用 `test_chat_lines` 列給作者選，再帶 `lineId`。
- `QUOTA`：點數不夠，或今天的免費線路次數用完 → 告訴作者，問要不要換線路，不要自己換。
- `UNAVAILABLE`／`BUSY`：讓給真人玩家、線路暫時失敗，或作者正在網站上生成；稍後再送，不扣點。
