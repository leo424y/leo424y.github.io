Apache Airflow 官方文件將 workflow 表示為 DAG，DAG 由任務及其依賴構成；Scheduler 監控 DAG 與任務，在依賴完成後觸發任務，並把就緒工作交給 Executor。Airflow 3 的架構也將 DAG parsing、API Server、Scheduler 與執行元件等職責分開。

Airflow 的設計價值在於用程式碼定義流程，提供排程、依賴、重試與執行狀態管理。它適合有明確時間表及任務依賴的工作流程；若需求是資料資產的宣告式血緣或任務本身長時間等待外部訊號，需比較其他模型。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://airflow.apache.org/docs/apache-airflow/stable/concepts/overview.html](https://airflow.apache.org/docs/apache-airflow/stable/concepts/overview.html)
* [https://airflow.apache.org/docs/apache-airflow/stable/scheduler.html](https://airflow.apache.org/docs/apache-airflow/stable/scheduler.html)
* [https://airflow.apache.org/docs/apache-airflow/stable/concepts/dags.html](https://airflow.apache.org/docs/apache-airflow/stable/concepts/dags.html)
* 證據界線：官方文件，版本持續更新；本文以 2026 年 12 月可見的 Airflow 3.4 文件作為參考，不代表每一版的架構細節完全相同。
* 延伸卡片：
* [[note/DAG讓任務依賴可以被檢查與重用]]
* [[note/排程只處理執行時機編排還要處理流程語義]]
* [[term/資料編排]]
* 全書導讀：[[Orchestration_(computing)]]
