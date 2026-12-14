# Apple Park 園區漫遊

點中央 Apple Park 開啟 12 區導覽，或點環形大樓各段進入對應的產品島。圖標、園區布局與產品分區為卡通示意，非實際地圖。
非官方的 Three.js 互動導覽。12 島共 51 個產品、系列與服務項目，依 [Apple 台灣](https://www.apple.com/tw/) 產品導覽整理。各項產品卡連至原始頁面。規格為製作當時的靜態摘錄，未逐一收錄容量、顏色與商店配件。島嶼、角色、時段及路線是虛構展示，並非官方合作或相容性聲明。

![全景](preview.png)

前端為單一 index.html，需連線載入 Three.js 0.160.0。用 HTTP 提供即可，英文加 ?lang=en。首次提供操作說明，手機一指平移、雙指旋轉及縮放。

## 選用統計

目前 tracking 為 false，沒有送出造訪資料。若日後啟用，在 Vercel 連接 Upstash Redis，配置 UPSTASH_REDIS_REST_URL、UPSTASH_REDIS_REST_TOKEN 或 KV_REST_API_URL、KV_REST_API_TOKEN，在 index.html 將 tracking 改為 true 並重新部署包含 api/visits.mjs 的專案。金鑰只放在伺服器端。

每次頁面載入算一次造訪，以本機隨機 ID 的 HMAC 區分瀏覽器。平均秒數計算分頁可見時間，每 15 秒與離開時回報。日期以首次請求的台北日期為準，顯示最近 30 個有紀錄的日期。這是示範計數器，無法排除機器訪問或辨識跨裝置的同一使用者。

## English edition

[Campus Explorer](en.html) opens directly in English. The 12 campus areas and product pairings are illustrative. External product links open Apple Taiwan in Traditional Chinese.
