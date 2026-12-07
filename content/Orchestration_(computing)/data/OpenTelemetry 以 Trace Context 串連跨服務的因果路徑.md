OpenTelemetry 文件說明 context propagation 如何在服務間傳遞 trace ID 與 span ID，使分散在不同程序及網路邊界的 traces、metrics、logs 可以關聯。當服務 A 呼叫服務 B，B 可建立屬於同一 trace 的子 span，重建請求經過多個元件的因果鏈。

對編排系統而言，可觀測性不能只看單一任務的 log；要能從整體 workflow ID 追蹤每個分支、工作者、工具呼叫、重試與外部訊息，才能定位真正的故障源頭。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://opentelemetry.io/docs/concepts/context-propagation/](https://opentelemetry.io/docs/concepts/context-propagation/)
* [https://opentelemetry.io/docs/specs/otel/trace/data-model/](https://opentelemetry.io/docs/specs/otel/trace/data-model/)
* 證據界線：開放標準與官方文件；實際追蹤品質依 instrumentation、上下文傳遞與資料保留政策而定。
* 延伸卡片：
* [[note/可觀測性要能重建一次流程的完整因果路徑]]
* [[term/分散式追蹤]]
* [[term/可觀測性]]
* 全書導讀：[[Orchestration_(computing)]]
