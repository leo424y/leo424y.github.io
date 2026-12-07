Hong 等人的 MetaGPT 於 ICLR 2024 發表，將軟體公司中的角色分工與標準作業程序（SOP）編碼到提示序列中，讓多個 LLM Agent 依照產品經理、架構師、工程師等角色產生可檢查的中間產物。研究指出，天真串接 LLM 可能使邏輯不一致與幻覺逐步累積；明確流程和中間驗證可改善協作。

MetaGPT 的重要理念不是「角色越多越好」，而是把協作協定、交付物格式與檢查點制度化，讓代理者之間有共同可驗證的工作介面。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html)
* 證據界線：ICLR 2024 同儕審查論文；其實驗結果依特定軟體工程基準及模型版本，不能直接外推到所有領域。
* 延伸卡片：
* [[note/多代理系統需要描述角色互動與演化而不只是任務串接]]
* [[note/中間產物讓代理者交接可驗證]]
* [[term/代理者編排]]
* 全書導讀：[[Orchestration_(computing)]]
