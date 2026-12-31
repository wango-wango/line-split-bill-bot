# LINE 分帳機器人 — 規格（SPEC）

> 版本：v0.6（2026-12-31）｜完整需求分析書：知識庫 `wango-wango/wang-knowledge-base` 的 `projects/line-split-bill-bot-requirements.md`（以分析書為準，兩邊不一致時先改分析書）｜狀態：待 Wang 確認，尚未施工

## 誰做
- **施工與維運：皮皮（Muse）**，不進 Claude 派工佇列（知識庫 `projects/claude-dispatch-queue.md` 2026-12-30 修訂，Wang 2026-12-31 確認）。
- 每個 Part 完成後由 **Wang 審查**才 merge；merge 與上線只由 Wang 本人確認。

## 做法
一個加進 LINE 群組的分帳機器人：群組裡記「誰付了多少、分給誰」，最後算出「誰轉給誰多少」，轉帳次數越少越好。

沿用旅遊小幫手 `line-travel-helper-pipi` 的 LINE 核心：webhook 與 `X-Line-Signature` 簽章驗證、選單卡、session、帳本、LIFF ID token 驗證。未來公開版整合成旅遊小幫手的分帳模組，不叫使用者加兩個機器人進同一群組。

## 架構
- Next.js on Vercel（API Route 接 webhook＋LIFF 記帳頁）。
- Supabase（Postgres），只由伺服器用 service role 存取；表名避免和旅遊小幫手現有的 `members`、`expenses` 撞名。
- **只用 Reply API，不主動推播**（LINE 輕用量每月 200 則不碰）。
- 以 `webhookEventId` 去重；Channel Secret／Access Token 只放 Vercel 環境變數，不進 repo（本 repo 公開）。
- **LIFF 找帳本**：LINE 從 2023-02-06 起不再把群組 ID 給 LIFF，所以 `/記帳` 回的連結帶隨機帳本代碼；後端驗 LINE Login ID token 取得 userId，確認是這本帳的成員才寫入，否則回 403。
- **Supabase 一週沒活動會暫停**：用每天一次、不發訊息的排程讀資料庫保持活動。

## 第一版功能
| 指令／按鈕 | 作用 |
|---|---|
| `/開帳 名稱` | 開一本活動帳（同群組同時只開一本） |
| 「加入」按鈕 | 加入這本帳 |
| `/加人 名字` | 幫拿不到 LINE 資料的成員手動加名字（這些人由其他成員代記） |
| `/記帳` | 開 LIFF 記帳頁：項目、付款人、金額、勾分攤對象、均分或各填金額 |
| `/明細` | 列出全部帳目 |
| `/刪除 編號` | 刪掉記錯的一筆（記帳人或開帳人；軟刪除） |
| `/結算` | 最少轉帳的結算卡片（greedy，最多成員數 − 1 筆） |
| 「已還款」按鈕 | 標記一筆轉帳完成 |
| `/清帳` | 關帳 |
| `/說明` | 指令說明 |

- 金額一律整數元；均分除不盡時每人無條件捨去，剩下的由付款人吸收。
- 關帳 60 天後刪除帳本與成員名稱；只存 LINE userId 與顯示名稱。

## 不做（第二版）
每日提醒推播、文字快速記帳「晚餐 1200 @小明」、多幣別、收據辨識、匯出、同群組多本帳。

## 分期
Part 1 帳本與結算（純邏輯＋測試）→ Part 2 群組指令＋資料表（Part 1 進 UAT）→ Part 3 LIFF 記帳頁（Part 2 進 UAT）→ UAT 總驗 → PROD 打版本標籤。每個 Part 之後是 Wang 的審查格。

## 待 Wang 決定
1. 程式放本 repo（公開）還是做在旅遊小幫手 repo 當模組？
2. 沿用旅遊小幫手的 LINE 官方帳號，還是另開分帳專用帳號？
