Dagster 的 Software-defined Assets 將資料表、檔案或模型等持久化資產，與產生或更新它的程式定義及上游資產關係放在一起。每個資產包含可識別的 AssetKey、上游依賴與計算函式；因此系統可以呈現 lineage，並判斷下游資產是否因上游更新而過期。

這代表資料編排可以從「先安排任務」轉向「先描述希望存在的資料資產及其來源」。對資料產品、知識庫同步與可重現研究流程而言，資產導向模型能讓資料新鮮度、責任歸屬與依賴圖更容易被理解。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://docs.dagster.io/concepts/assets/software-defined-assets](https://docs.dagster.io/concepts/assets/software-defined-assets)
* [https://docs.dagster.io/concepts/assets](https://docs.dagster.io/concepts/assets)
* 證據界線：Dagster 官方文件，說明其產品模型；宣告式資產並不自動保證資料正確，仍需品質檢查與來源驗證。
* 延伸卡片：
* [[note/資料編排的核心對象是資料資產及其血緣]]
* [[note/宣告式資產模型比任務清單更接近資料產品思維]]
* [[term/資料血緣]]
* 全書導讀：[[Orchestration_(computing)]]
