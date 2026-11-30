# Beamup

> 想到就寫，Blip 幫你傳上去。

首頁住著一隻像素外星人（預設是 **Blip**）。點舞台下方的名字，或到「外觀」頁，可以隨時換成其他角色：

| 角色 | 特色 |
|---|---|
| **Blip** | 綠色小外星人，顏色跟著配色換 |
| **Zorp** | 獨眼紫怪，好奇心超重，很愛東張西望 |
| **Pom** | 粉紅麻糬，最愛被摸頭 |
| **Glim** | 會飄的水母星人，觸手會一直擺動 |
| **Bolt** | 戴頭盔的機器人星人，愛跳機器人舞 |
| **Mumu** | 纏滿繃帶的木乃伊星人，繃帶縫裡的眼睛會發光，常常想睡 |

換角色時會有一道光束把原本的吸上去，再把新的送下來。

互動方式（每隻都一樣）：
- **戳他**會有反應（嚇一跳、怕癢、冒愛心、轉圈圈）；**連戳 5 下**他會頭暈。
- **長按**是摸摸頭。**點空地**他會走過去。
- 放著不管，他會自己散步、東張西望、跳舞、接星星，偶爾會有飛碟來找他，或**自己開飛碟兜風**（開飛碟時點空地，他會往那邊飛）；太久沒理他就會睡著，戳一下會醒來。
- 他也會提醒你：還有幾件待辦、有沒有逾期、下一個行程是什麼。

### 養成：每天來看他
點舞台右下角的「Lv.／能量／🔥天數」進入**小屋**：
- **連續天數**：每天第一次打開算一天，斷一天就重算。小屋會顯示最近 5 週的出席點點。
- **能量**：每小時少 1 點。新增或完成待辦、寫筆記、加行程都會掉一顆星星給他吃，補回能量。能量太低時他會垂頭喪氣、喊肚子餓。
- **等級**：做事會累積經驗值升級。
- **配件**（達成條件就解鎖，可以在小屋穿上）：

  | 配件 | 解鎖條件 |
  |---|---|
  | 派對帽 | 完成第 1 件待辦 |
  | 小花 | 連續使用 3 天 |
  | 太陽眼鏡 | 寫 5 篇筆記 |
  | 蝴蝶結 | 完成 20 件待辦 |
  | 皇冠 | 連續使用 7 天 |

### 萬用輸入「丟給 Blip」
首頁的輸入框隨便打一句話，會自動判斷要存成哪一種，下方會即時顯示判斷結果：

| 你打的 | 會變成 |
|---|---|
| `明天 14:00 跟廠商開會` | **行程**（有日期也有時間） |
| `週五交期末報告 #專案A` | **待辦**，截止日週五（只有日期） |
| `!! 回覆審查意見` | **待辦**，高優先 |
| 多行，或超過 60 字 | **筆記**（第一行當標題） |
| 開頭寫 `待辦`／`筆記`／`行程` | 照你指定 |

判斷錯了的話，點輸入框下面的「待辦／筆記／行程」就能改。「貼上」可以把剪貼簿的內容放進來，搭配下面的 Siri 捷徑使用。

### Siri 快速記錄與每天提醒
這兩項都用 iPhone 內建的「捷徑」完成，不需要伺服器。App 裡的 **設定 › 提醒與快速記錄** 有一步一步的說明和可以直接複製的文字：
- **Siri 快速記錄**：說「嘿 Siri，丟給 Blip」→ 捷徑把你說的話拷貝起來 → 打開 Beamup 點「貼上」→ 送出。也可以設定成輕點手機背面兩下，或按動作按鈕。
  （iPhone 不允許捷徑直接打開主畫面上的網頁 App 並帶入文字，所以要多點一下「貼上」。）
- **每天提醒我**：用捷徑的「個人自動化」，每天早上、晚上各跳一則通知提醒你打開 Beamup。
- **待辦到期提醒**：在設定裡打開「有截止日的待辦加到提醒事項」，並建立「加入提醒」捷徑。有截止日的待辦就會加進 iPhone「提醒事項」，到期當天由系統提醒。


iPhone 用的「待辦 / 筆記 / 行程」三合一小工具。打開後有三個入口：

| 功能 | 在 App 內 | 同步到 |
|---|---|---|
| **待辦事項** | 新增（可一次多行）、編輯、勾選完成、篩選 | 你自己的專案管理工具（Webhook，新增／修改／完成／刪除都會通知） |
| **筆記** | 寫筆記、加標籤、☰ 看全部筆記（可搜尋、依標籤篩選） | OneNote 指定分區（公司帳號），標籤會寫進頁面標題與內文 |
| **行程** | 輸入一句話，即時預覽解析結果；可以修改 | iPhone 內建行事曆（透過 iOS 捷徑），或公司 Outlook 行事曆 |

介面採用 iOS 原生風格（大標題、圓角分組清單、線條圖示、毛玻璃導覽列）。首頁右上角的 🎨 可以切換 **8 組配色**（經典、莫蘭迪、海洋、森林、日落、薰衣草、櫻花、石墨），以及 **自動／淺色／深色** 顯示模式。

這是 **網頁 App（PWA）**：不需要 Mac 編譯、不需要 Apple 開發者年費，用 Safari「加入主畫面」後就像一般 App。
所有資料存在手機本機，只有按下同步時才會送到你設定的服務。

---

## 1. 部署（擇一，都免費）

> 給不熟 GitHub 和 Cloudflare 的人：[`setup.html`](setup.html) 是一步一步的圖文教學（部署後在 `你的網址/setup.html`），從 Fork、部署到 Cloudflare、加到 iPhone 主畫面，到連接 Folio、Mothership、行事曆都有。

App 是純靜態檔案，不需要建置步驟，把整個資料夾放上任何 HTTPS 靜態主機即可。

- **Cloudflare Pages**（推薦，私人 repo 也免費）：Workers & Pages → Create → Pages → 連結這個 GitHub repo → Build command 留空、Output directory 填 `/` → 部署。
- **GitHub Pages**：repo → Settings → Pages → Source 選 `Deploy from a branch`，選分支與 `/ (root)`。（免費方案 repo 需為公開）
- **Netlify / Vercel**：匯入 repo，不需建置指令。

部署好後會得到像 `https://xxx.pages.dev/` 的網址，後面設定 Microsoft 登入會用到。

### 加到 iPhone 主畫面
用 **Safari** 開啟網址 → 分享按鈕 → **加入主畫面**。之後從主畫面圖示開啟。

### 本機試跑
```bash
npm start          # http://localhost:8080
npm test           # 行程語句解析的單元測試
```

---

## 2. 行程：一句話進 iPhone 行事曆

### 支援的寫法
```
2026/11/12 9:30-12:00 @會議室 [期末審查會議]      ← 固定格式
2026/11/12 9：00-10：00 院前瞻期末報告會議         ← 隨意寫（全形符號也可以）
115/11/12 14:00-15:00 [審查]                      ← 民國年
明天 下午2點半-4點 @台大 [口試]
下週三 10:00 例會 #專案A                           ← 只寫開始時間 → 預設 60 分鐘
11/20 員工旅遊                                    ← 沒寫時間 → 全天
```
- 日期：`YYYY/MM/DD`、`MM/DD`、`YYYY-MM-DD`、`11月12日`、民國年、今天/明天/後天、週X/下週X
- 時間：`9:30-12:00`、`9：30～12：00`、`9點-10點半`、上午/下午/晚上
- `@地點`、`[名稱]` 或 `【名稱】`；沒有括號時，剩下的文字就是名稱；有括號時多的文字放進備註
- `#標籤` 會寫進備註

### 寫入方式（設定 › 行程 切換）

**A. iOS 捷徑（推薦，全自動寫入內建行事曆）**——只需建立一次：

1. 打開「捷徑」App → 右上角 **＋** → 把捷徑命名為 **加入行程**（要跟 App 設定裡的名稱一樣）。
2. 加入動作 **「從輸入取得辭典」**（Get Dictionary from Input），輸入選「捷徑輸入」。
3. 加入 6 個 **「取得辭典值」**（Get Dictionary Value），分別取得鍵：`title`、`start`、`end`、`location`、`notes`、`allDay`。
4. 加入 **「如果」**：`allDay` 的辭典值 **是** `1`
   - 「如果」區塊裡：加入 **「加入新行程」**，標題 = `title`，開始 = `start`，結束 = `end`，打開「全天」，位置 = `location`，備忘錄 = `notes`，並選擇要寫入的行事曆。
   - 「否則」區塊裡：再加入一個 **「加入新行程」**，設定同上，但「全天」關閉。
   - （不常用全天行程的話，可以省略「如果」，只放一個「加入新行程」。）
5. 第一次執行時，iOS 會詢問是否允許存取行事曆，請按允許。

在 App 按「加入行事曆」後，會自動跳到捷徑執行並寫入行事曆。完成後點左上角的「◀ 返回」就能回到 App。
行事曆可以選 iCloud、Google 或 Outlook，只要那個帳號已經加入 iPhone，就會跟著同步。

**修改行程**：在行程頁的「最近加入」點一筆 → 「修改」。
- Outlook 模式會直接更新原本那筆。
- 捷徑和 .ics 模式只能**再新增一筆**，行事曆裡舊的那筆要手動刪掉。
- 想讓捷徑自動刪掉舊的：修改時送給捷徑的資料會多一個 `replace`（舊的 `title` 和 `start`）。在「加入行程」捷徑最前面加上：「如果 replace 有任何值 → 尋找行事曆行程（標題是 replace.title、開始日期是 replace.start）→ 刪除行事曆行程」。

**B. 行事曆檔案（.ics）**：不需要設定。按下後 iOS 會顯示「加入行事曆」畫面，要再按一次「加入」。

**D. Mothership（推薦搭配 iCloud／Google／Outlook 雙向同步）**：先在設定貼上 Mothership 連接碼，再把「行程 → 行事曆」選 Mothership。行程會變成 Mothership「行事曆」清單的卡片，再由 Mothership 寫進它連接的行事曆並保留時段；在這裡修改或刪除，行事曆上的那一筆也會跟著改或刪，不會重複。

**C. 公司 Outlook 行事曆**：用第 3 節的 Microsoft 登入直接寫進 Outlook。如果 iPhone「設定 › 行事曆 › 帳號」已經加入公司帳號，內建行事曆也會顯示。切換到這個模式後，需要**登出再重新登入一次**，才會取得行事曆權限。

---

## 3. 筆記：送到 Folio

Folio 是你的另一個筆記 App（repo `folio`）。Beamup 的筆記會直接送進 Folio 的雲端同步，打開 Folio 就看得到：

1. Folio 要先部署好，並且已經設定跨裝置同步（Cloudflare 的 `SYNC_TOKEN`，見 Folio 的 README）。
2. Beamup → **設定 › 筆記**：填 **Folio 網址**（例如 `https://folio.xxx.workers.dev`）和**同步密碼**（就是 `SYNC_TOKEN`），按「測試連線」。
3. 之後寫筆記按「送到 Folio」，或在首頁萬用輸入框送出筆記，就會出現在 Folio 的 **Beamup › 收件匣**：
   - 一篇筆記一頁，標題前面加上 `[標籤]`，第一行列出 `#標籤`。
   - 內文的 `- [ ] 事項`、`- [x] 事項` 會變成 Folio 的勾選清單。
   - 修改後再送會**更新同一頁**；在 Beamup 刪除筆記，Folio 那頁也會一起刪。
   - 「Beamup」筆記本和「收件匣」分區可以在 Folio 裡改名，Beamup 不會改回來。

設定了 Folio 之後，筆記就不會再送到 OneNote。

### 跨裝置同步（手機、電腦共用同一份資料）

Beamup 的資料平常只存在每個瀏覽器自己裡面。打開 **設定 › 跨裝置同步** 後，待辦、筆記、行程、標籤、外星人和設定會存到上面那個 Folio 同步伺服器（紀錄 key 以 `bu:` 開頭，Folio App 會略過），每台打開同步的裝置會自動互相更新：打開 App、回到畫面、有變動時，以及開著時每 30 秒。

1. 先在資料最完整的那台（通常是手機）打開同步。
2. 新裝置：填好同樣的 Folio 網址和同步密碼，再打開「跨裝置同步」。原本就有的資料會合併進來。
3. 主畫面的 Beamup 和 Safari 裡的 Beamup 算兩台，各自要打開一次。

兩台都改了同一筆時，後同步的那台的版本會留下來。

## 3-1. （選用）筆記送到 OneNote（公司帳號）

App 透過 Microsoft 官方的 Microsoft Graph API 在你選定的分區建立頁面。頁面格式如下：
- 標題：`[會議][專案A] 會議記錄`
- 第一行：`標籤：#會議 #專案A`，接著是筆記內容

之後在 OneNote 搜尋 `#會議` 或 `[會議]`，就能依標籤整理。

### 標籤怎麼用
- 在標籤框輸入名稱後按 **Enter**，或打 **逗號**，就會新增。用注音選字時按空白鍵不會誤加。
- 點標籤的**名字**可以改名（只改這篇），點 **×** 可以移除。
- 筆記清單右上角的「標籤」（或寫筆記時的「管理標籤」）可以：
  - 預先建立常用標籤，寫筆記時直接點選。
  - 重新命名：所有筆記一起改；改成已存在的名稱會合併。
  - 刪除：從所有筆記移除。
- 改名或刪除不會更新已經送到 OneNote 的頁面。

### 需要先註冊一個 App（一次性，免費）
1. 用公司帳號登入 <https://entra.microsoft.com>（或 portal.azure.com → Microsoft Entra ID）→ **應用程式註冊** → **新增註冊**。
2. 名稱隨意，例如「Beamup」；支援的帳戶類型選 **「僅此組織目錄中的帳戶」**。
3. 重新導向 URI：平台選 **「單頁應用程式 (SPA)」**，填入 App「設定 › Microsoft 帳號」顯示的網址（也就是你部署的網址，例如 `https://xxx.pages.dev/`）。
4. 建立後，複製 **應用程式 (用戶端) 識別碼** 和 **目錄 (租用戶) 識別碼**。
5. **API 權限** → 新增 → Microsoft Graph → 委派的權限，勾選 `Notes.Create`、`User.Read`；要用 Outlook 寫行程的話，再勾 `Calendars.ReadWrite`。
6. 回到 App → 設定：填入用戶端識別碼、租用戶識別碼（或公司網域，例如 `contoso.com`）→ **登入 Microsoft 帳號** → **載入我的筆記本分區** → 選擇統一筆記的分區。

> **公司帳號常見狀況**
> - 如果你沒有權限註冊 App，或登入時出現「需要系統管理員核准」，請把上面的步驟 1–5 交給 IT 處理（只需要 `Notes.Create` 這類最小權限）。
> - 只會列出存在你 OneDrive 的筆記本。SharePoint 團隊網站或別人共用給你的筆記本，不在清單裡。
> - 在 IT 核准之前，可以先用筆記頁的 **「分享到 OneNote App…」**，透過 iOS 分享選單手動送出。
> - 公司的登入工作階段約 24 小時後可能需要重新登入（純前端 App 的安全限制）。到期時 App 會提示，送不出去的筆記會保留，下次開 App 會自動重試。

---

## 4. 待辦：送到你自己的專案管理工具

### 送到 Mothership（不用自己架伺服器）
1. 打開 Mothership → 設定 → **Beamup** → 產生並複製連接碼（`pm1.` 開頭）。第一次要先在 Supabase 執行 Mothership 的 `supabase/inbox.sql`。
2. 回到 Beamup → 設定 → 「待辦事項 → 專案管理工具」，把連接碼貼進第一格，按「測試連線」。

之後新增的待辦會直接變成 Mothership 雙層模式上方「待辦」清單的卡片（高優先進「急件」），修改、勾選完成也會同步。Token 欄位不用填。

反過來也會跟：在 Mothership 刪除（進垃圾桶）、勾選完成、改標題或到期日，Beamup 打開或切回來時（開著的時候每 30 秒）也會照著改；行程改名、改時間或刪除也一樣。Beamup 這邊剛改、還沒送到的，以 Beamup 為準。需要 Mothership 的 `supabase/inbox.sql` 是 2026/10 之後的版本（有 `beamup_pull`），舊的話重跑一次即可。

### 送到自己的伺服器（Webhook）

到「設定 › 待辦」填入 **Webhook 網址**，以及選填的 Token。待辦有變動時，App 會送出：

```http
POST {webhookUrl}
Content-Type: application/json
Authorization: Bearer {token}        ← 有填 token 才會帶

{
  "type": "todo.created",            ← 見下表
  "id": "8d1f…（App 端 UUID，可用來去重）",
  "remoteId": "R1",                  ← 你的伺服器之前回傳的 id，第一次是 null
  "title": "寫期末報告",
  "note": "",
  "due": "2026-11-12",               ← 或 null
  "priority": "high",                ← low | normal | high
  "tags": ["專案A"],
  "done": false,
  "doneAt": null,
  "createdAt": "2026-10-08T12:00:00.000Z",
  "updatedAt": "2026-10-08T12:00:00.000Z",
  "source": "beamup"
}
```

| type | 什麼時候送 |
|---|---|
| `todo.created` | 第一次同步這筆待辦 |
| `todo.updated` | 修改內容、勾選完成或取消完成（看 `done`） |
| `todo.deleted` | 在 App 裡刪除（只有同步過的才會送；離線時先記著，連上網路或下次打開時重送）。Mothership 收到後會把卡片移到「封存」 |

- 回應 2xx 就算成功。如果回應 `{"id": "..."}`，App 會記下遠端 id。
- 「測試連線」按鈕會送出 `{"type": "ping"}`，請直接回 2xx。
- **伺服器必須開啟 CORS**（App 是從瀏覽器直接呼叫），至少要允許你 App 的網域、`POST` 方法，以及 `Content-Type`、`Authorization` 標頭，也要回應 `OPTIONS` 預檢請求。

最小伺服器範例（Node.js / Express）：
```js
app.use('/api/todos', (req, res, next) => {
  res.set('Access-Control-Allow-Origin', 'https://xxx.pages.dev');
  res.set('Access-Control-Allow-Methods', 'POST, OPTIONS');
  res.set('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  if (req.method === 'OPTIONS') return res.sendStatus(204);
  next();
});
app.post('/api/todos', express.json(), async (req, res) => {
  if (req.headers.authorization !== `Bearer ${process.env.TODO_TOKEN}`) return res.sendStatus(401);
  if (req.body.type === 'ping') return res.json({ ok: true });
  const task = await createTask(req.body);   // 寫進你的專案管理工具，記得用 req.body.id 去重
  res.json({ id: task.id });
});
```
同步失敗（離線、伺服器沒開）時，待辦會標示「同步失敗」。下次開 App、網路恢復，或在首頁按「重試」時，會自動重送。

---

## 專案結構
```
index.html             App 入口
manifest.webmanifest   加入主畫面用的設定
sw.js                  離線快取
css/style.css          樣式（支援深色模式）
js/app.js              畫面與路由
js/themes.js           配色組合（要新增配色改這裡）
js/icons.js            線條圖示
js/mascot.js           外星人的動作、互動與繪圖
js/aliens.js           外星人角色圖鑑（要新增角色改這裡）
js/capture.js          萬用輸入的自動分類
js/pet.js              養成規則（能量、等級、連續天數、配件解鎖）
js/store.js            本機資料儲存
js/parser.js           行程語句解析
js/sync/todo.js        待辦同步（Mothership 連接碼或 Webhook）
js/sync/microsoft.js   Microsoft 登入（PKCE）、OneNote、Outlook
js/sync/calendar.js    iOS 捷徑網址、.ics 產生
js/sync/folio.js       筆記送到 Folio（Folio 的 /api/changes）
js/sync/cloud.js       跨裝置同步（存在 Folio 的同步伺服器，key 以 bu: 開頭）
tests/                 單元測試（node --test）
```

## 注意
- 資料存在 Safari 網站資料裡。iOS 在 App 長期沒開時可能會清除：打開跨裝置同步就有一份在雲端，否則請偶爾到「設定 › 匯出備份」存一份。
- 刪除筆記不會刪掉 OneNote 頁面；修改已送出的筆記，要再送一次（會建立新頁面）。
- 修改程式後，手機會在下次開啟時於背景下載新版，再下一次開啟才會套用。
