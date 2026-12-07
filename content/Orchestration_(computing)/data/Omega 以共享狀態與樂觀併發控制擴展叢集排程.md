Schwarzkopf 等人在 EuroSys 2013 發表 Omega，指出單體式叢集排程器可能限制新功能部署速度、資源利用率與叢集成長。研究提出以共享狀態、平行排程器及無鎖樂觀併發控制，讓多個排程器可以並行提出資源配置，再處理狀態衝突。

Omega 代表的設計取捨是：中央化有利於全域視野與一致決策，但可能形成吞吐量與演進速度的瓶頸；平行化排程則提升擴展性，卻必須面對競爭、衝突及協調成本。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://research.google/pubs/omega-flexible-scalable-schedulers-for-large-compute-clusters/](https://research.google/pubs/omega-flexible-scalable-schedulers-for-large-compute-clusters/)
* 證據界線：同儕審查的 EuroSys 研究，以 Google 叢集工作負載為背景；研究方法和當年的硬體／系統條件需與今日平台分開理解。
* 延伸卡片：
* [[note/中央協調提升可見性卻可能形成瓶頸]]
* [[note/資源編排必須同時考量公平性與利用率]]
* [[term/資源排程器]]
* 全書導讀：[[Orchestration_(computing)]]
