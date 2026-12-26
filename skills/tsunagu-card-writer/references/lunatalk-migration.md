# 從 LunaTalk 搬卡

需要兩邊的 MCP 都連上：LunaTalk 的 Card Writer（讀）和 Tsunagu（寫）。只搬作者自己的卡。

## 步驟

1. **讀卡**：LunaTalk `role_find` 找到卡，`role_get` 讀出完整內容。
2. **匯入**：把 `role_get` 的輸出**原樣**交給 Tsunagu `import_card` 的 `content`（不要自己改欄位）。平台會：
   - 對應欄位（roleName → name、roleDesc → summary、roleDetailDesc → description、roleWelcome → firstMessage、roleOutputContract → outputContract、isR18 → rating…）；
   - 把內嵌世界書拆成獨立的書並綁好；
   - 從 objects.lunatalk.ai 下載頭像與背景（roleAvatar → avatar、roleBackground → cover），轉成 WebP；
   - 一律建成**私人卡**（LunaTalk 上公開的也一樣，要重新送審）。
3. **版面規則（一定要另外搬）**：版面規則和完整卡片 CSS 不在 `role_get` 裡。用 LunaTalk `role_get_author_asset` 讀，把回傳的 `authorAsset` 物件**整個原樣**傳給 Tsunagu `update_card_layout` 的 `lunatalkAuthorAsset`（不要同時帶 layoutRules）。規則是空的（status = none）才可以跳過。
4. **照 `lunatalkWarnings` 修**：
   - 規則超過條數上限：先合併。
   - replace 裡的 `$hp` 這類具名取值不支援：改成 `$1`、`$2` 群組。
   - 常駐區塊（mountTrigger、mountLayer）、開場網頁（openingPage）沒有對應：不會搬過來，要改寫。
   - 規則或開場白裡有 `<script>`、`onclick`、`onerror` 的面板程式：卡片 HTML 不執行 JS，要**改寫成互動面板**（見 layout-and-panel.md）。按鈕的 onclick 填輸入框可以改成 `<hc-btn send="…">`。
5. **面板改寫**：LunaTalk 面板靠掃描畫面或讀 DOM，這裡改用 `aitai.on('messages')` 讀 AI 回覆原文、`aitai.storage` 存進度。外部的 script／css 要內嵌；圖片用 `upload_panel_asset`。開場白或設定裡提到「右下角按鈕」「雲端存檔」等 LunaTalk 介面的說法要跟著改。
6. **內文的圖片**：開場白、世界書、版面規則裡 `https://objects.lunatalk.ai/…` 的圖照原網址就會顯示，可以先不動。作者想留在自己的圖庫時：
   - 先用 `list_gallery` 看剩餘張數與容量，不夠就問作者要搬哪些；
   - 把網址整批給 `upload_gallery_image` 的 `urls`（一次最多 30 個）。`pending` 的過幾秒再送一次，`failed` 看說明；同一個網址重複送不會重複存；
   - 用回傳的 `sourceUrl` → `url` 對照，換掉內文裡的網址。
   - **不要自己下載圖片、轉檔，或寫腳本包 base64**：很慢，也會被作者電腦的防毒軟體當成威脅擋下。
7. **狀態**：LunaTalk 靠掃描畫面；這裡要 stateSchema＋`<state>{JSON}</state>`。有數值面板的卡要補 stateSchema，並在 outputContract 要求輸出 `<state>`。
8. **檢查**：`get_card` 看 `review.missingForSubmit`（通常缺題材分類）、`preview_display` 帶一段真實 AI 回覆、有試玩權限就玩幾輪。
9. **送審**：照 submit-checklist.md，問過作者再送。

## 常見差異

- LunaTalk 的 jailbreak 欄位：放 systemPrompt 或 postHistory。
- XMLV3：照常輸出即可，平台會轉成 HTML；Theme V3 主題不支援。
- 世界書條目：keywords → keys、isConstant → constant；triggerRegion 只保存、不生效。
- 標籤：roleTag 只留文字；題材分類要另外用 `update_card` 的 categories 選。
- 匯入重跑會建出第二張卡，先用 `list_cards` 查有沒有同名的。
