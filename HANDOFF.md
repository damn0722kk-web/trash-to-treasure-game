# 交接檔：廢物改造王盲盒挑戰（Trash-to-Treasure Mystery Box Challenge）

最後更新：2026-12-12

## 1. 專案背景

- 課程：教學媒體與運用，期末報告（第四組）。報告日期：12/18。
- 教案：龍騰版普高英文第一冊 Lesson 7〈From Trash to Triumph〉，對象是高一，共 4 節課。
- 課文內容：巴拉圭 Cateura 垃圾掩埋場的孩子 Ada，用廢棄物做成樂器，組成 Recycled Orchestra。
- 議題：SDG 1（消除貧窮）、SDG 12（責任消費與生產）。教學策略是 Story Mountain 加任務型教學（TBLT）。
- 張心瑜負責第 4 節「Trash-to-Treasure 廢物改造王」的**互動遊戲**。
- 報告時台下是大學部同學，重點是**體驗 AI 結合教學**，不是練文法。
- 組內共編文件（Google Docs，教案提案）：https://docs.google.com/document/d/13BVtrLsmViPf_WooqjE0qdbe966S9bdf0mBc3EPsSvU/edit
- 報告簡報範本（Canva）：https://www.canva.com/design/DAHdfeBUFZU/8HEqLx3B4fE5EpbKSPq8zw/edit
- 遊戲的配色是照這份範本設計的（見第 4 節）。

## 2. 遊戲現況

- 遊戲時間約 5 分鐘，同學掃 QR code 開 GitHub Pages 網址，用自己的手機或電腦操作。
- 沒有倒數計時、分組選單、上台分享、畫廊、投票、頒獎（使用者要求刪掉）。分享改成：各組下載海報 PNG，上傳到班上的 Padlet，老師再挑組別分享。
- 整個遊戲只有一頁，分 5 步驟（2026-12-13 依組員回饋改版，加入和 AI 的來回互動）：
  1. **抽盲盒**：點綠色回收桶抽「盲盒 A 廢棄物」，點藍色回收桶抽「盲盒 B 情境」。下方有「重新抽卡」。
  2. **想點子**：輸入改造成品（每種廢棄物有 3 個點子按鈕），「誰會受益」依情境自動帶入，口號選填。
  3. **問 AI 怎麼做（不用登入）**：網頁依卡片產生兩個英文問題（怎麼做、使用者可能遇到什麼問題），按鈕複製並開啟 ChatGPT／Gemini。同學依 AI 的回答自己寫 How we made it 與 Why it matters（選填），兩句直接印在海報上。
  4. **請 AI 畫圖（要登入）**：頁面有登入提醒。A：用「積木」（畫什麼／用什麼做／在哪裡給誰用／風格）自己寫英文提示詞，再複製並開啟 AI；卡住才打開「求救卡」看完整提示詞。B：第一張圖出來後抽「改圖任務卡」（7 種，例如 Make it look safe and friendly for kids.），用英文叫 AI 修改，並記下最後一次對 AI 說的話。
  5. **做海報**：C 選擇 AI 畫的圖放進海報；D 下載 PNG、按「複製貼文內容」（標題、做法、第一次與最後一次的提示詞）、開啟 Padlet 上傳。
- 注意：ChatGPT 與 Gemini 都要登入才能畫圖，免費帳號每天張數有限；第 3 步的文字聊天不用登入。
- 海報風格隨機：開啟網頁、重新抽卡、換點子時從 3 種版型裡隨機挑。

### 盲盒內容

- A 廢棄物（6 張）：寶特瓶 plastic bottles、舊牛仔褲 old jeans、壞掉的雨傘 broken umbrellas、紙箱 cardboard boxes、鐵鋁罐 metal cans、廢棄輪胎 used tires。每張卡有中英名稱、一句英文描述、2 個單字、3 個點子。
- 鐵鋁罐的點子「a camping stove」已換成「a phone stand」（避免用火的安全疑慮）。
- B 情境（4 張）：偏鄉兒童教育 Rural Education、流浪動物收容 Stray Animal Shelter、戶外露營防災 Camping & Disaster Prep、校園環保生活 Green Campus。每張卡有中英名稱、需求描述、受益者 who、場景 scene。
- 抽卡在各自裝置上隨機抽，不同組之間不會互相避開重複。

### 海報的 3 種版型（1000×1250 SVG，由程式組版）

1. **回收桶風**：照 Canva 範本做的。奶油底配米色斑點、角落地球加葉子、墨綠大標、中間大圓框放作品，左右 BEFORE／WHERE 徽章，黃色緞帶口號、三格說明框、四色回收桶和樹苗。
2. **剪報風**：照課本 p.153〈The War Called Off〉舊報紙頁做的。牛皮紙底、撕邊剪報、報頭 THE TRASH TIMES、頭條、作品像照片用膠帶貼上、兩欄說明、黃色引言框放口號、回收罐小提琴。
3. **故事山風**：照課本 Story Mountain 做的。天空、太陽、綠色山、左 BEFORE、山頂 AFTER（作品）、右 FOR WHO，下方三格說明框。

文字排版規則：口號和副標一律縮成一行；說明框超過行數會在最後加「…」，不會整句被切掉。

### 海報文字從哪裡來

- 標題、頭條、三格說明是程式依抽到的卡片和點子自動組出來的；口號優先用同學自填的。
- 在 GitHub Pages 上**不會**呼叫 Claude。AI 的部分是同學用 ChatGPT／Gemini 畫圖，再放進海報。

### 在 Claude artifact 裡多一個功能（選用）

- 如果把同一份 index.html 發布成 Claude artifact，頁面偵測到 `claude.use('sample')` 時會多出「讓 Claude 直接生成海報」按鈕，由 Claude 寫標題、口號、說明並畫 SVG 貼紙。GitHub Pages 上會自動隱藏，不影響。
- 注意：Claude 帳號要滿 18 歲，所以這個功能不能給高一學生用；只適合老師自己示範。
- 解析 Claude 回覆時已經容許「**TITLE:**」這類粗體格式。

## 3. 檔案與發布

- 原始檔：`index.html`（單一檔案，CSS 和 JS 都在裡面，沒有建置步驟）。
- GitHub repo（王家楷的帳號）：https://github.com/damn0722kk-web/trash-to-treasure-game
- 網址（GitHub Pages，給同學掃 QR code 的就是這個）：https://damn0722kk-web.github.io/trash-to-treasure-game/
- 學姊帳號下的舊版 https://github.com/yuule0424-create/trash-to-treasure-game 保留不動，報告不用它。
- 外部資源：Google Fonts（Rammetto One、Fredoka、Noto Sans TC）。海報 SVG 內只用系統字型（Arial Black、Arial、Georgia），轉 PNG 時字型才不會跑掉。
- **Padlet 連結**：在 index.html 的 `<script>` 開頭找到 `const PADLET_URL='';`，把班上 Padlet 牆的網址貼進引號裡，第 3 步就會出現「開啟 Padlet」按鈕。沒填就不顯示。

## 4. 配色（來自 Canva 報告範本）

| 用途 | 色碼 |
|---|---|
| 奶油底 | #FFF7F2 |
| 米色斑點 | #F6E7DA |
| 墨綠（標題、文字、描邊） | #254135 |
| 回收綠 | #49B967 |
| 回收藍 | #6C9BCF |
| 回收黃 | #F9D831 |
| 回收紅 | #F44F39 |
| 橘（主按鈕） | #F4821F |
| 葉綠 | #67954A |
| 土棕 | #764F32 |
| 牛皮紙（剪報風底色） | #E9D3B5 |

網頁本身有深色模式（light-dark()）。海報一律是淺色。

## 5. 待辦

- [x] 新版 index.html 已上傳到 damn0722kk-web/trash-to-treasure-game，並開啟 GitHub Pages。
- [x] Padlet 牆已建立並填進 `PADLET_URL`：https://padlet.com/damn0722kk/trash-to-treasure-posters-s026bavp7yvfcnroogn5 （欄位版型：最左邊是「範例 Example（照這樣上傳）」欄，放了一張範例海報和上傳步驟；接著是第 1、2、3、5、6 組。第 4 組是報告組自己，所以沒有欄位。有連結的訪客可直接張貼，不用登入）。範例海報檔也放在 repo 的 example-poster.png。
- [ ] 上台前用手機（iPhone 和 Android 各一台最好）實測一輪：ChatGPT 是否有帶入提示詞、圖片能不能存下來再選進海報、下載／分享 PNG、上傳 Padlet。
- [ ] 提醒同學：ChatGPT／Gemini 要先登入，畫圖約需 30–60 秒。
- [ ] 製作 QR code 放進簡報。

## 6. 使用者偏好與注意事項

- 使用者用繁體中文溝通，網頁介面是中英雙語。
- 版權：不放課本照片或 Canva 範本圖片（課本照片受版權保護，也有真實孩子的臉）。所有圖案都是照課本和範本元素重新畫的原創 SVG。
- 使用者重視：版面好看、一看就懂、操作要短（約 5 分鐘）、跟報告範本風格一致。
