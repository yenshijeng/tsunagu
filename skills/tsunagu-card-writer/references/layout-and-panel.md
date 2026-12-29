# 版面、狀態與互動面板

細節與完整 API 見 `get_format_guide` 的 layout、state、components、panel 四節。

## 顯示模式（layoutRules.renderMode）

- `auto`（預設）：出現 XMLV3 標籤就用 XMLV3，否則看有沒有 HTML。
- `markdown`、`html`、`xmlv3` 可以指定。
- HTML 在隔離的沙盒裡顯示：**不執行 JavaScript**，`<script>`、`on*` 屬性、`<iframe>`、`<form>` 都無效。互動用 hc-* 元件：
  - `<hc-btn send="文字">`：填進玩家輸入框，不會自動送出。
  - `hc-bar`、`hc-stat`、`hc-tag`、`hc-collapse`、`hc-form`（搭配 hc-input、hc-radio、hc-checkbox）。
- 卡片裡的圖用 `upload_gallery_image` 存進作者圖庫；LunaTalk 的圖直接給網址（`urls`）。
- 外部圖片只允許白名單主機；夾帶第二個網址的代抓網址一律封鎖。

## 版面規則（layoutRules.rules）

find／replace 清單，把 AI 回覆裡的標記換成版面。注意：

- 條數有上限，存檔時任何一條有問題整份拒絕。
- 規則在伺服器限時執行，太複雜的 regex 會被略過。
- 用 `preview_display` 帶一段真實的 AI 回覆確認效果。

## 狀態（stateSchema + `<state>`）

模型在每則回覆最後輸出 `<state>{"affection":55}</state>`，平台拿掉、驗證、存檔，再交給狀態欄（panelHtml 的簡化 Mustache 範本）。

- 欄位型別：number（可設 min／max）、enum、string、boolean、list。
- 在 `outputContract` 寫清楚每輪要輸出 `<state>`、哪些欄位怎麼變。
- 數字超出範圍會夾回範圍，型別錯的沿用上一輪，所以不用怕一次寫壞。

## 互動面板（app）

作者自己寫的一份網頁（HTML＋CSS＋JS），玩家在聊天室按按鈕打開。工具：`set_card_panel`、`get_card_panel`、`remove_card_panel`、`upload_panel_asset`、`delete_panel_asset`。

- 沙盒**不能連網**：所有 CSS、JS 內嵌在同一份 HTML；圖片、音效用 `upload_panel_asset` 上傳後以檔名引用。
- 用全域物件 `aitai`：`await aitai.ready()`、`aitai.on('messages', …)` 讀目前分支的訊息、`aitai.send({ text, mode: 'fill', keep: true })` 填輸入框（`keep: true` 會保留玩家打到一半的字、接在下一行；不帶就整個換掉）、`aitai.attach(text)` 把面板資料附在玩家下一則訊息、`aitai.storage` 存檔。
- 要在幾秒內載入完成；面板不能是玩這張卡的必要條件（有些玩家不會打開）。
- 不蒐集或外傳玩家資料、不冒充網站介面，違反會被停用。
