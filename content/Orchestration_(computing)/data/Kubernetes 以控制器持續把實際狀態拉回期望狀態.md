Kubernetes 官方架構文件將叢集分為 control plane 與 worker nodes；其 Controller 是持續執行的控制迴圈，觀察叢集目前狀態，再採取動作使其更接近期望狀態。這是一種不同於只執行一次任務的控制模型：系統在整個生命週期持續觀察、比較與調整。

這個模型適合管理長期存在的服務與基礎設施資源，但需要處理控制迴圈的延遲、重複事件、最終一致性及控制器本身故障。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://kubernetes.io/docs/concepts/architecture/](https://kubernetes.io/docs/concepts/architecture/)
* [https://kubernetes.io/docs/concepts/architecture/controller/](https://kubernetes.io/docs/concepts/architecture/controller/)
* 證據界線：Kubernetes 官方文件，說明平台抽象；實際控制器行為依資源類型與實作而異。
* 延伸卡片：
* [[note/控制平面以持續回饋維持系統狀態]]
* [[note/宣告式系統依靠調和迴圈而不是一次性命令]]
* [[term/調和迴圈]]
* 全書導讀：[[Orchestration_(computing)]]
