AWS Prescriptive Guidance 將 Saga 描述為跨多個微服務協調一系列本地交易的模式。交易成功時向前推進；若後續步驟失敗，系統可以透過補償交易撤銷或修正先前已完成的效果。Saga 可用 choreography 或 orchestration 實作：前者由服務發布事件並各自反應，後者由中央協調器追蹤全流程並呼叫參與服務。

Saga 不等於資料庫 ACID rollback。補償通常是新的業務操作，可能無法完全逆轉現實世界的副作用，因此必須設計冪等性、補償順序、重試與人工處理。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-patterns.html](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-patterns.html)
* [https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/saga-pattern.html](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/saga-pattern.html)
* 證據界線：雲端架構指引，提供模式與適用條件；具體交易語義仍須依領域定義。
* 延伸卡片：
* [[note/Saga把失敗復原設計成明確的補償流程]]
* [[note/冪等性讓重試不會重複造成副作用]]
* [[term/Saga模式]]
* 全書導讀：[[Orchestration_(computing)]]
