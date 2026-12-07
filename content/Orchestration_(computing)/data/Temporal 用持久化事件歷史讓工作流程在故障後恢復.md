Temporal 將 Durable Execution 作為核心能力：工作流程每一步的事件會寫入持久化 Event History；當 Worker 或程序中斷後，另一個 Worker 可以重播歷史，重建工作流程狀態並從先前進度繼續。已完成的 Activity 會使用歷史中記錄的結果，而不是在重播時再次執行外部副作用。

這種模型適合跨越長時間、等待外部訊息、需要重試或必須經歷部署及基礎設施故障的業務流程。它也對 Workflow 程式碼提出確定性要求，並鼓勵把外部 I/O 放在 Activity 中。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://docs.temporal.io/durable-execution](https://docs.temporal.io/durable-execution)
* [https://docs.temporal.io/workflows](https://docs.temporal.io/workflows)
* [https://docs.temporal.io/encyclopedia/event-history](https://docs.temporal.io/encyclopedia/event-history)
* 證據界線：官方文件說明 Temporal 的產品語義；「故障如同不存在」是產品抽象，不代表永久故障、錯誤資料或錯誤業務決策會自動消失。
* 延伸卡片：
* [[note/長流程需要持久化狀態而不是只依賴程序記憶體]]
* [[note/確定性重播把狀態還原變成可驗證流程]]
* [[term/持久執行]]
* 全書導讀：[[Orchestration_(computing)]]
