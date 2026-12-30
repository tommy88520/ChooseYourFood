# 程式碼建議(第二輪)

上次的 7 點都改好了，而且改得很完整：README、DTO、快取清理、測試、環境變數、電話篩選都有做。Google 登入有檢查 `aud`，收藏用 `findByIdAndUserId` 擋住別人的資料，叫醒後端時只重送 GET 和登入，這些細節都處理得很好。以下是這次可以再進步的地方：

## 上線

1. **白天定時叫醒後端**：現在的叫醒機制是被動的，每天第一個打開網頁的人還是要等 1～2 分鐘。可以在 [cron-job.org](https://cron-job.org) 設一個排程：
   - 網址：`https://<後端網址>/api/health`
   - 時區：`Asia/Taipei`
   - 排程：`*/10 7-21 * * *`(每天 07:00～21:50，每 10 分鐘一次)

   Render 閒置約 15 分鐘才休眠，所以白天會一直醒著，晚上讓它睡，省下免費時數。一天約 15 小時，一個月約 465 小時，24 小時不睡則要 744 小時。前端現有的叫醒機制要保留，夜間或 Render 重新部署時還是用得到。

## 後端

2. **同時搜尋同一個地點會失敗**：兩個人在差不多的時間搜尋同一個位置時，兩邊都查不到快取，都會呼叫 Google，第二筆存快取時會被 `cacheKey` 的 UNIQUE 擋下來。這時使用者會收到 409「資料重複或格式不符」，而且次數已經扣掉了。可以在存快取的地方 catch `DataIntegrityViolationException` 並忽略，搜尋結果照樣回傳。
3. **Entity 不要用 `@Data`**：`@Data` 會自動產生 `toString`、`equals`、`hashCode`。`FavoriteRestaurant` 的 `user` 是 LAZY 載入，一旦被印出 log 或拿來比對，就可能觸發多餘的查詢或 `LazyInitializationException`。Entity 改用 `@Getter`、`@Setter` 就好，DTO(record)不用改。
4. **資料表變更改用 Flyway(之後再做)**：`ddl-auto=update` 只會新增欄位，不會改名或刪除欄位，正式環境的資料表會和程式慢慢對不上。等資料表比較穩定以後，可以改用 Flyway 管理。

## 前端功能

5. **新增收藏時沒填必填欄位，按下去沒有反應**：`addRestaurant` 只有在名稱和類別都有填時才執行，沒填就什麼事都不會發生。可以改用 `el-form` 的 `rules` 加上 `validate()`，讓欄位下方直接顯示「必填」。
6. **口袋名單的「類別」可以改成下拉選單**：現在是自由輸入，容易出現「麵食」和「麵類」這種同義但不同字的類別，之後篩選會分散。可以改成 `el-select` 並加上 `filterable allow-create`，選項用搜尋結果的那幾個類別，同時保留自己輸入的彈性。
7. **兩份篩選畫面合併成一個元件**：`NearbyFilter.vue` 和口袋名單的篩選幾乎一樣，價位選項也重複寫了好幾次(包含新增表單)。可以抽出一個 `FilterBar` 元件和一份價位選項常數。

## 前端外觀

功能都有了，但畫面看起來像 Element Plus 的預設後台，不太像一個「決定今天吃什麼」的網站。主要原因和改善方向如下：

8. **主角不明顯**：網站最好玩的功能是「今天吃什麼」，現在卻夾在搜尋結果和口袋名單中間，只有一顆綠色按鈕。建議做成首頁最上方的大區塊，搭配一個大按鈕和抽籤動畫(例如店名快速輪播後停下來)，抽中的店用大卡片顯示。
9. **卡片太多、一頁太長**：登入後一頁疊了 7 張卡片(搜尋、篩選、結果、抽籤、新增、篩選、清單)，而且外面還有一層區塊標題，看起來很雜。建議：
   - 已經有 `vue-router`，可以把「找餐廳」和「口袋名單」拆成兩頁，上方用分頁切換，手機改成底部導覽列。
   - 「新增餐廳」表單平常收起來，按「＋ 新增」才用 `el-dialog`(手機用 `el-drawer`)打開。
   - 篩選和搜尋放在同一張卡片，不要各佔一張。
10. **沒有自己的風格**：全部都是預設的藍色和灰色。可以在 `style.css` 覆蓋 Element Plus 的主色，例如換成食物感的橘色(`--el-color-primary: #f97316`)，再加上 logo 或標題字體(例如 Google Fonts 的 Noto Sans TC 粗體)，整體印象就會差很多。
11. **電腦版的結果用表格太像後台**：可以改成跟手機一樣的卡片，排成 2～3 欄的格狀。類別篩選可以改成一排可以點的標籤(`el-check-tag`)，比下拉選單直覺。
12. **說明文字太多**：搜尋區塊有 3 條說明，可以只留「今日剩餘 X 次」，其他收進 `el-tooltip` 或「ⓘ」圖示裡。

## SEO 與分享

大部分功能要登入才看得到，搜尋引擎能收錄的其實只有首頁的歡迎畫面和隱私權政策頁，所以重點是讓這兩頁被找到，並且讓網址貼到 LINE 或 FB 時有好看的預覽。

13. **在 `index.html` 補上 meta 標籤**：目前只有 `<title>食物挑選器</title>`。LINE、FB 抓預覽時不會執行 JavaScript，所以這些標籤要直接寫在 `index.html` 裡：
    ```html
    <meta name="description" content="不知道今天吃什麼?用目前位置搜尋附近餐廳,篩選類別和價位後隨機幫你抽一間。" />
    <meta property="og:title" content="食物挑選器|今天吃什麼?" />
    <meta property="og:description" content="搜尋附近餐廳,隨機幫你決定今天吃什麼。" />
    <meta property="og:image" content="https://<網址>/og-image.png" />
    <meta property="og:url" content="https://<網址>/" />
    <meta property="og:type" content="website" />
    <meta name="twitter:card" content="summary_large_image" />
    <meta name="theme-color" content="#f97316" />
    <link rel="canonical" href="https://<網址>/" />
    ```
    `og-image.png` 建議做成 1200×630，放在 `public/`。
14. **每一頁有自己的標題**：在 router 的路由加上 `meta: { title: '隱私權政策' }`，再用 `router.afterEach` 設定 `document.title`。這樣分頁和搜尋結果上會顯示「隱私權政策|食物挑選器」。
15. **補上 `robots.txt` 和 `sitemap.xml`**：放在 `frontend/public/`。sitemap 只要列出 `/` 和 `/privacy`。上線後到 Google Search Console 提交 sitemap，就能看到收錄狀況。
16. **找不到的網址要顯示 404 頁**：`_redirects` 會讓所有網址都回傳首頁，而且狀態是 200，像 `/abc` 這種亂打的網址也會被當成正常頁面。可以在 router 加一個 `/:pathMatch(.*)*` 路由顯示「找不到頁面」，並在那一頁加上 `<meta name="robots" content="noindex">`。
17. **Element Plus 改成用到才載入**：`main.js` 現在用 `app.use(ElementPlus)` 加上完整的 CSS，整套元件都會打包進去，首次載入比較慢，也會影響 Google 評分的載入速度(Core Web Vitals)。可以改用 `unplugin-vue-components` 和 `unplugin-auto-import`，只打包有用到的元件。改完可以用 `npm run build` 比較打包大小，再用 Chrome 的 Lighthouse 測分數。
18. **(進階)把首頁做成預先產生的 HTML**：現在首頁是空的 `<div id="app">`，內容要等 JavaScript 跑完才出現。Google 能處理這種情況，但其他搜尋引擎不一定。之後如果想認真經營搜尋流量，可以用 `vite-ssg` 這類工具，在打包時就把 `/` 和 `/privacy` 產生成 HTML。

建議先做第 8、9、10 點(外觀)和第 13 點(meta 標籤)，改動不大，但差別最明顯。
