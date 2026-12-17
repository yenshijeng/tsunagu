# 送審前檢查

## 必填（缺了送不出去）

`get_card` 回傳的 `review.missingForSubmit` 會列出還缺的項目：

- 名稱
- 簡介（summary）
- 封面（用 `set_card_images` 設）
- 開場白（firstMessage 或任一則其他開場白）
- 角色設定（description、personality、scenario、systemPrompt 任一格；多人物卡的成員設定也算）
- 題材分類至少一個（`update_card` 的 categories）

## 建議再看一次

- 分級對不對：有性描寫要 r18（目前成人區未開放，r18 卡不能公開）；有暴力或輕度性暗示考慮 r15。分級只升不降。
- 受眾（audience）選對入口：男性向、女性向或不限。
- 簡介和開場白沒有錯字、沒有 LunaTalk 介面的說法。
- `validate_card` 沒有錯誤；`preview_display` 開場白顯示正常。
- 角色、世界觀不侵犯他人著作權；不涉及未成年人的性內容；不收集玩家真實個資。
- 有試玩權限的話至少玩過幾輪。

## 送審

1. 把檢查結果整理給作者，**問作者要不要送審**。
2. 作者同意後呼叫 `submit_for_review`，帶 `authorConfirmed: true`。
3. 回傳的狀態：AI 審核中、等人工審核、或直接被擋（附理由）。之後用 `get_card` 的 `review` 查結果；被退回時 `lastReview` 有理由，修好可以再送。
4. 新卡送審有冷卻時間（送一張新卡後要等幾小時才能送下一張），被擋時照訊息告訴作者。
