OpenAI Agents 文件把多代理者編排的關鍵問題描述為：專家代理者是否接手對話，或由管理者保留最終回覆權。Handoffs 把控制權交給專家；Agents as tools 則讓主代理者呼叫專家作為有界能力並保留最終整合責任。SDK 亦提供 agent loop、guardrails、sessions 及 tracing 等基礎能力。

架構選擇應取決於責任歸屬，而不只是代理者角色數量。當輸出需要統一格式、權限檢查與一致責任主體時，manager-as-controller 往往更容易審核；當專家要直接與使用者溝通時，handoff 才更自然。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://developers.openai.com/api/docs/guides/agents/orchestration](https://developers.openai.com/api/docs/guides/agents/orchestration)
* [https://openai.github.io/openai-agents-python/](https://openai.github.io/openai-agents-python/)
* [https://developers.openai.com/tracks/building-agents](https://developers.openai.com/tracks/building-agents)
* 證據界線：供應商官方文件，描述 SDK 的設計與功能；不構成框架間的獨立效能比較。
* 延伸卡片：
* [[note/代理者編排首先要決定誰承擔最終責任]]
* [[note/人類核准應設在不可逆與高影響操作之前]]
* [[term/代理者編排]]
* 全書導讀：[[Orchestration_(computing)]]
