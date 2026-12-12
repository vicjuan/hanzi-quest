# Hanzi Quest 國字冒險島

Hanzi Quest v0.1 是以繁體中文與注音呈現的國字書寫練習遊戲，使用單一 HTML 檔案提供家庭練習體驗。

## 開始使用

下載或 clone 本專案後，使用現代瀏覽器開啟 `index.html` 即可開始，不需要安裝套件或建置。使用時需要網路連線，以載入筆順 JSON 資料。

```sh
git clone https://github.com/vicjuan/hanzi-quest.git
cd hanzi-quest
open index.html
```

上面的 `open` 指令適用於 macOS；其他系統可直接以瀏覽器開啟檔案。

## 練習功能

- 提供「一起走」、「大風吹」兩課共 20 個國字，以及預設的易錯字特訓範圍。
- 支援初級描字、中級淡字、高級自己寫三種難度。
- 使用滑鼠、觸控或觸控筆逐筆書寫，檢查筆畫起點、方向與位置。
- 提供下一筆提示、重新書寫、音效與通關星星。
- 家長專區顯示各字完成次數與錯筆次數。

## 資料與隱私

練習紀錄透過 `localStorage` 儲存在目前瀏覽器中；若瀏覽器禁止儲存，僅保留本次遊戲紀錄。程式不使用攝影機，也不會上傳書寫紀錄。

筆順資料來自 [g0v 常用國字標準字體筆劃資料](https://github.com/g0v/zh-stroke-data)，源自教育部舊版筆順學習網，透過 GitHub Raw 或 jsDelivr 讀取。現行筆順可參考[教育部國字標準字體筆順學習網](https://stroke-order.learningweb.moe.edu.tw/)。

本版本為家庭練習原型，尚未逐字與現行課本核對；筆畫判定為程式近似比對。

## 專案結構

- `index.html`：完整遊戲頁面，包含樣式、字表與互動邏輯。
- `README.md`：專案介紹與使用說明。
