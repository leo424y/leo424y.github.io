Spotify Engineering 於 2022 年分享資料編排服務遷移經驗：當時公司每天運行約 20,000 條批次資料管線，定義散布於 1,000 多個 repository，由 300 多個團隊擁有。原本常用 Luigi 與 Flo，團隊後來推動轉換，並說明既有工作流程如何封裝、部署與交由平台排程執行。

這是一篇實務經驗文章，重要處在於提醒：資料編排工具的選擇不只看 DAG 語法，也會影響程式碼封裝、部署、團隊責任、平台標準化、可觀測性與開發者體驗。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://engineering.atspotify.com/2022/03/why-we-switched-our-data-orchestration-service](https://engineering.atspotify.com/2022/03/why-we-switched-our-data-orchestration-service)
* 證據界線：企業工程團隊的第一手經驗分享，不是受控實驗；其規模數據屬於 Spotify 在文章發布時的描述。
* 延伸卡片：
* [[note/資料編排的核心對象是資料資產及其血緣]]
* [[note/編排工具的選擇也是組織設計的選擇]]
* [[term/資料編排]]
* 全書導讀：[[Orchestration_(computing)]]
