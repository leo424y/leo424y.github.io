Burns、Grant、Oppenheimer、Brewer 與 Wilkes 在 ACM Queue 2016 回顧 Borg、Omega 和 Kubernetes 的長期經驗，整理十年間容器與叢集管理的設計教訓。文章把不同架構放在演進脈絡中理解，凸顯 API、控制器、排程與使用者體驗對平台成功的重要性。

其價值不在於把 Kubernetes 視為 Borg 的簡單複製，而在於看到大型系統的核心問題逐漸被抽象成可宣告的資源、控制器與持續協調機制。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://research.google/pubs/borg-omega-and-kubernetes/](https://research.google/pubs/borg-omega-and-kubernetes/)
* 證據界線：經驗回顧文章，適合理解設計脈絡；不是獨立的效能比較實驗。
* 延伸卡片：
* [[note/控制平面以持續回饋維持系統狀態]]
* [[term/容器編排]]
* [[term/調和迴圈]]
* 全書導讀：[[Orchestration_(computing)]]
