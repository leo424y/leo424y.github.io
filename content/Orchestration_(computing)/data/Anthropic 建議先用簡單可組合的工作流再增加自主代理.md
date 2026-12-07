Anthropic 於 2024 年分享其與多個產業團隊合作建置 AI Agent 的經驗，主張成功系統常由簡單、可組合的模式構成，而非一開始導入複雜框架。文章區分預先定義程式路徑的 workflows 與由模型動態控制流程的 agents，並介紹 prompt chaining、routing、parallelization、orchestrator-workers、evaluator-optimizer 等常見模式。

關鍵建議是依任務的不確定性選擇自治程度：可明確拆解的流程優先使用可預測工作流；只有當任務需要依輸入動態決定子任務時，才增加 Agent 的自主規劃。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://www.anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)
* [https://www.anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)
* 證據界線：產業實務經驗文章，而非隨機對照研究；應視為設計指南，不是不同 Agent 模式的普遍效能定律。
* 延伸卡片：
* [[note/確定性任務先採用明確工作流比自主Agent更容易治理]]
* [[note/動態任務需要比靜態DAG更豐富的執行模型]]
* [[term/代理者編排]]
* 全書導讀：[[Orchestration_(computing)]]
