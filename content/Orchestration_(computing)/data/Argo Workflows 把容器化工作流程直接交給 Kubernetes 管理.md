Argo Workflows 是 Kubernetes 原生的 workflow engine，以 DAG 或 steps 定義工作流程，可使用容器工作、參數與 artifacts，支援條件、迴圈、重試、timeout、暫停／恢復、取消、排程及指標。它把工作流程執行與 Kubernetes 的資源調度、Pod 生命週期整合。

這種選擇適合已以 Kubernetes 作為主要執行平台、希望將工作流程宣告與容器部署整合的團隊；但也意味著使用者需要理解 Kubernetes 的資源、權限、儲存與故障模型。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://argo-workflows.readthedocs.io/en/latest/](https://argo-workflows.readthedocs.io/en/latest/)
* [https://github.com/argoproj/argo-workflows](https://github.com/argoproj/argo-workflows)
* 證據界線：官方專案文件，功能可能隨版本變動；採用前應核對叢集相容性、權限模型與維運負擔。
* 延伸卡片：
* [[note/執行平台與工作流程引擎解決不同層次的問題]]
* [[term/容器編排]]
* [[term/工作流程]]
* 全書導讀：[[Orchestration_(computing)]]
