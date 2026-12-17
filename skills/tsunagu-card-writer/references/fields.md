# 欄位與上限（概略）

精確數字以 `get_format_guide`（topic: fields）為準；以下是寫作時的參考。

## 角色卡

| 欄位 | 用途 |
| --- | --- |
| name（必填） | 卡名 |
| nickname | 暱稱，`{{char}}` 優先用它 |
| userName | 玩家在這張卡的預設名字（`{{user}}`） |
| summary | 廣場與卡片頁的簡介（送審必填） |
| description | 角色與世界設定，主要內容放這裡 |
| personality、scenario | 性格、情境 |
| systemPrompt | 每輪都送給模型的規則（LunaTalk 的 jailbreak 也放這裡或 postHistory） |
| postHistory | 放在對話歷史之後、最貼近回覆的指令 |
| outputContract | 每輪回覆的格式與模板，含 `<state>` 輸出要求 |
| firstMessage、altGreetings | 開場白與其他開場白，可含 HTML（hc-* 元件）或 XMLV3 |
| starterReplies | 第一句候選，玩家點了只填進輸入框 |
| exampleDialogue、talkExamples | 對話範例 |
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

## 不能用 MCP 改的

visibility、presentation、extensions、import_meta。刪除卡片與世界書要在網站上做。
