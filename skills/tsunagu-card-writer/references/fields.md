# 欄位與上限（概略）

精確數字以 `get_format_guide`（topic: fields）為準；以下是寫作時的參考。

## 角色卡

用途欄的粗體是網站編輯頁上的名稱，跟作者說話時用這個名稱，不要只講英文欄位名。

| 欄位 | 用途 |
| --- | --- |
| name（必填） | **角色名稱** |
| nickname | **角色暱稱**，`{{char}}` 優先用它 |
| userName | **角色怎麼稱呼你**：玩家在這張卡的預設名字（`{{user}}`） |
| summary | **簡介**：廣場與卡片頁顯示（送審必填） |
| description | **角色設定**：角色與世界的設定，主要內容放這裡 |
| personality | **個性摘要**：一段簡短的個性描述，大部分卡寫在角色設定就夠 |
| scenario | **情境** |
| systemPrompt | **給模型的總指示**：每輪都送給模型的規則（LunaTalk 的 jailbreak 也放這裡或 postHistory） |
| postHistory | **每輪最後的提醒**：放在對話歷史之後、最貼近回覆的指令 |
| outputContract | **回覆格式規則**：每輪回覆的格式與模板，含 `<state>` 輸出要求 |
| firstMessage、altGreetings | **開場白**與**其他開場白**，可含 HTML（hc-* 元件）或 XMLV3 |
| starterReplies | **開場預設行動建議**：玩家還沒說話時顯示在開場白下方，點了只填進輸入框 |
| exampleDialogue、talkExamples | **對話範例**與**對話範例清單（JSON）** |
| tags | 自由標籤 |
| categories | 廣場分類（題材送審必選至少一個） |
| rating | general／r15／r18；只能調高，私人卡才能調低 |
| audience | all（不限）／male（男性向）／female（女性向）：給誰玩，不是角色性別 |
| kind | single 或 ensemble（多人物，成員 2–8 位，用 cast） |

長文字欄位每格可以寫很長（數萬字），但整張卡有總大小上限；設定太多就搬到世界書。

## 世界書

- 獨立的書，再綁到卡上；一張卡最多 10 本，順序就是組提示的順序。
- 條目：title、category、keys（主關鍵字）、secondaryKeys（有填就要主＋次都命中）、content、constant（常駐）、priority。
- regex 關鍵字有每輪時間額度，整張卡建議不超過約 100 個。
- 每本書最多 3,000 筆條目；批次操作用 `batch_entries`。

## 圖片

封面、頭像與多人物卡的成員頭像用 `set_card_images` 換（不在 `update_card` 的欄位裡）。

## 不能用 MCP 改的

visibility、presentation、extensions、import_meta。刪除卡片與世界書要在網站上做。
