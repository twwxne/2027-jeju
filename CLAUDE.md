# 濟州島 2027 旅遊手冊

旅遊日期：2027/3/22（一）– 3/27（六），6 天 5 夜。KHH（高雄）→ CJU（濟州），台灣虎航。
兩位使用者：**Wone** 和 **Hsiao**。網頁是旅途中用手機打開的手冊，用 GitHub Pages 發布：
https://twwxne.github.io/2027-jeju/

## 工作方式

- 使用者說要「加／改／刪」什麼，就只做那件事。**不要自己排行程、不要擅自加內容。**
- 單一檔案專案：全部都在 `index.html`（HTML + CSS + JS），沒有建置步驟、沒有框架。
- 介面文字用**繁體中文**。店名旁附韓文原名，地址只放韓文。
- 每次改完先檢查 JS 語法，再回報：
  ```
  node -e "const h=require('fs').readFileSync('index.html','utf8');const m=h.match(/<script>([\s\S]*)<\/script>/);try{new Function(m[1]);console.log('JS OK')}catch(e){console.log('ERR',e.message)}"
  ```
- 使用者說要推送才 `git commit` / `git push`（main 分支，推完 GitHub Pages 約 1–3 分鐘更新）。

## 頁面結構

首頁是深色底的登機證（KHH → CJU，右上角 D-day 倒數），右側有 6 個按鍵，點擊後下方面板換內容。
`renderPanel(key)` 依 key 分派：

| 按鍵 | key | 渲染函式 | 資料 |
|---|---|---|---|
| 每日行程 | `itinerary` | `renderItinerary()` | `itineraryData` |
| 美食地圖 | `spots` | `renderFoodMap()` | `foodMapData` |
| 住宿資訊 | `food` | `renderNote()` | `panelData`（尚未做） |
| 交通與租車 | `transport` | `renderTransport()` | `transportData` |
| 行前備註 | `stay` | `renderChecklist()` | `checklistGroupsWone` / `checklistGroupsHsiao` |
| 記帳本 | `packing` | `renderLedger()` | Google Sheet |

注意 key 和名稱是歷史包袱（例如 `food` 其實是住宿、`packing` 其實是記帳本），不要隨意改名。

## 美食地圖：新增店家

在 `foodMapData` 的 `central`（中部）/ `west`（西部）/ `east`（東部）/ `south`（南部）的 `items` 陣列加物件。所有欄位都是選填：

```js
{
  name: '宇進解酒湯',            // 中文店名
  nameKr: '우진해장국',          // 韓文店名，顯示在店名旁
  address: '제주 제주시 서사로 11', // 字串；多間分店用陣列
  avgCost: '400~500',            // 只寫數字，前面的「人均」標籤由程式加
  note: '備註文字',              // 顯示成可展開的「備註」，換行用 <br>
  image: 'data:image/jpeg;base64,...', // 照片（見下）
  mapUrl: 'https://map.naver.com/...', // 「地圖」按鍵
  mapLinks: [{label:'地圖(咸德店)', url:'...'}], // 多間分店時用，取代 mapUrl
  catchtableUrl: 'https://www.catchtable.net/...', // 「候位」按鍵
  hours: [                       // 可展開的「營業時間」
    { day:'週三', lines:[ {label:'營業時間', value:'10:00 - 17:00'},
                         {label:'休息時間', value:'14:00 - 15:00'},
                         {label:'最後點餐', value:'16:30'} ] },
  ],
}
```

細節：
- `hours` 每天一筆，照使用者貼來的順序（Naver 資料通常從週三開始，週一、週二放最後），不用重排；每天都一樣時可寫一筆 `day:'每天'`。`lines` 的 label 隨店家不同（本館/別館、營業時間/休息時間/最後點餐）。
- 連結網址在 JS 字串裡，`&` 要寫成 `&amp;`（因為最後會進 HTML 的 `href`）。使用者貼來的 Naver Map 網址整段原樣使用。
- 按鍵樣式（地圖／候位）是同一種橘色膠囊 `.map-link`，放在 `.food-links` 一排，位置在營業時間下方。

### 照片處理

使用者會直接貼圖。縮到最長邊 640px、JPEG quality 78，轉 base64 以 data URI 嵌入 `image`（單張約 40–100KB）：

```python
from PIL import Image; import base64, io
im = Image.open('原圖.png').convert('RGB'); im.thumbnail((640,640))
buf = io.BytesIO(); im.save(buf,'JPEG',quality=78,optimize=True)
print('data:image/jpeg;base64,' + base64.b64encode(buf.getvalue()).decode())
```

目前 `index.html` 已約 700KB。店家變多後，可考慮改成放進 `images/` 資料夾再用相對路徑引用（要先跟使用者確認）。
圖片放在卡片右側，點擊會開燈箱放大（`.lightbox`，用事件委派，不用另外綁）。

## 每日行程

`itineraryData` 有 6 天（`d1`–`d6`，對應 3/22–3/27），每天 `items: []` 目前是空的。項目格式：

```js
{ time:'09:00', title:'地點或活動', note:'備註' }
```

## 交通

`transportData` 目前有兩班航班（`type:'flight'`）：
- IT670　KHH → CJU　2027/3/22 16:00–19:30
- IT675　CJU → KHH　2027/3/27 11:15–12:35

卡片顯示飛機圖示、「台灣虎航」、航班號，並有「官網」按鍵（連到台灣虎航官網）。要加租車/巴士等其他類型，需新增 `type` 與對應的卡片樣式。

## 行前備註（check list）

Wone 與 Hsiao **各一份獨立清單**（上下排列），因為兩人要帶的東西可能不同。
- 清單項目在 `checklistGroupsWone` / `checklistGroupsHsiao`，格式 `{ category, items:[{id, label}] }`。
- 增刪項目時，**只改使用者指定的那一位**。`id` 在同一位的清單內不可重複。
- 勾選狀態存在瀏覽器（`STORAGE_KEY = 'jeju-pretrip-checklist'`，`window.storage` 優先，退回 `localStorage`），各自的進度條分開計算。Wone 用橘色（`.person-a`），Hsiao 用藍綠色（`.person-b`）。

## 記帳本（接 Google Sheet）

- 後端是 Google Apps Script 網頁應用程式，網址在 `index.html` 的 `LEDGER_API`。
- Sheet 欄位（第一列標題，順序固定）：`日期 | 項目 | 金額 | 幣種 | 分類 | 備註 | ID`
- `GET` 回傳所有列（JSON 陣列，key 為中文標題）；`POST` 新增一列（`date,item,amount,currency,category,note`），`POST {action:'delete', id}` 依 ID 刪除。
- 新增的記錄由 Apps Script 產生 UUID 寫進 `ID`；**沒有 ID 的舊資料網頁不顯示刪除鈕**（刻意設計，避免誤刪）。
- 刪除按鍵為「刪除」膠囊樣式（珊瑚紅），點擊會先跳 `confirm` 確認。
- 總額依幣種分別加總（KRW / TWD / USD），不做匯率換算。
- 改 Apps Script 邏輯時，使用者必須在 Apps Script 重新部署「新版本」才會生效；網址通常不變。
- Apps Script 原始碼不在 repo 裡；需要時請使用者貼出現行版本再修改。

## 視覺風格

深色玄武岩色系，橘色為主要強調色。顏色都在 `:root` 變數：
`--basalt #17140F`（底）、`--cream #F6EFE2`（字）、`--tangerine #E8772E`（強調／按鍵）、`--teal #2C6E6A`、`--canola #93A93B`、`--coral #C15C4E`（刪除／警示）。
字型：標題 Fraunces、內文 Noto Sans TC、標籤與數字 Space Mono。

- 所有「連結／操作」按鍵統一用膠囊形：圓角 999px、細邊框、小字、hover 時淡淡填色（`.map-link`、`.transport-link`、`.ledger-delete`、`.region-tab`）。
- 可展開的內容一律用 `<details class="food-hours">`（營業時間、備註）。
- 手機優先：寬度小於 560–700px 時要能單欄顯示，不可水平捲動。
- 尊重 `prefers-reduced-motion`。
- 不加多餘的說明文字、不加使用者沒要求的裝飾。

## 已經試過、使用者不喜歡的

- 用濟州島形狀的 SVG 當區域切換按鍵（太醜）→ 現在美食地圖區域用普通文字按鍵：中部／西部／東部／南部。
- 首頁額外的「距離出發」卡片、「島嶼小知識」區塊 → 已刪除。D-day 只保留登機證右上角那個標籤。
