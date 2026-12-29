# LINE 分帳機器人 — Claude 派工規格（2026-12-29 皮皮海巡整理）

## 海巡結論（做法）

主流做法一致：LINE 官方帳號＋Messaging API Webhook＋後端＋資料庫，群組內打指令或開 LIFF 表單記帳，機器人回 Flex Message 卡片結算「誰欠誰多少」。

參考案例：
- 台灣兩人記帳 Bot：群組打「生魚片 -350」解析、Google Sheets 存帳、Flex 卡片回覆，指令 結算／明細／清帳／說明；後端由 Render 搬 Cloudflare Workers（免費方案休眠問題）。https://www.merano-tu.com/article/line-bot-accounting-dev-note
- 日本分帳 Bot：Next.js（Vercel）＋Supabase＋Vercel Cron 每日提醒，全部免費方案；最小化轉帳次數結算、含四捨五入、未付提醒、依群組分離。https://zenn.dev/ikyos0612/articles/line-warikan-bot-with-ai?locale=en
- 旅遊分帳 Bot：LIFF 頁面看明細與結算、greedy settle-up、Cloud Run 部署。https://github.com/neoxulinung/itinerary-manager/blob/HEAD/README.md

關鍵限制：
- LINE 免費方案每月訊息額度有限（案例提到約 200 則，群組回覆照人數計），提醒功能最吃額度，設計時要節制推播。
- Webhook 必須 HTTPS、驗 X-Line-Signature 簽章、reply token 約一分鐘過期、LINE 重送要去重（event id）。
- 官方帳號要開「加入群組」並關自動回應；Channel Secret／Access Token 只放環境變數，不進 repo、不進聊天室。

## 建議架構（與 Wang 既有棧一致）

- Next.js（Vercel）API Route 接 Webhook＋LIFF 分帳頁面
- Supabase（Postgres＋RLS，僅 server 存取）：groups／members／expenses／settlements／payments
- 結算：greedy 最小化轉帳，金額整數元、四捨五入規則寫明
- 指令：/記帳（LIFF 表單：項目、付款人、金額、分攤對象）、/結算、/明細、/清帳、/說明；文字快速記帳「晚餐 1200 @小明 @小華」為加分項
- 提醒：Vercel Cron 每日一次，未結清才推播（注意額度）
- 與餐廳點餐共用 Supabase／Vercel 經驗，但獨立 repo、獨立 LINE Channel

## 需求分析書階段（先做這個，不施工）

請 Claude 先產出需求分析書：使用者情境、指令清單、資料模型、結算演算法與四捨五入、額度估算、免費方案上限、資安（簽章驗證、token 管理、RLS）、部署步驟（含 Wang 要親自做的 LINE Developers Console 設定清單）、驗收測試案例。Wang 確認後才進開發佇列。
