Moritz 等人在 USENIX OSDI 2018 發表 Ray，提出面向新型 AI 應用的分散式框架。Ray 以統一介面表達 task-parallel 與 actor-based computation，並使用分散式排程器及具容錯能力的狀態儲存，支援需要大量動態任務與持續互動的應用。

這項研究提醒我們，計算編排器不只要處理靜態 DAG，也可能要處理執行期間才產生的任務、長期存在的 Actor、動態資源需求和狀態共享。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://www.usenix.org/conference/osdi18/presentation/moritz](https://www.usenix.org/conference/osdi18/presentation/moritz)
* [https://arxiv.org/abs/1712.05889](https://arxiv.org/abs/1712.05889)
* 證據界線：同儕審查的 OSDI 系統論文；論文中的效能數字來自特定實驗設定，不宜跨系統直接比較。
* 延伸卡片：
* [[note/動態任務需要比靜態DAG更豐富的執行模型]]
* [[term/工作者]]
* [[term/並行計算]]
* 全書導讀：[[Orchestration_(computing)]]
