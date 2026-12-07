AutoGen 是 Microsoft Research 團隊提出的開源框架，讓開發者以多個可對話代理組合 LLM 應用。代理可搭配模型、人類輸入與工具，依應用需求形成不同對話與協作模式。論文展示數學、程式、問答、供應鏈與線上決策等應用，並將多代理對話視為一種可調整的應用建構方式。

框架能提供協作機制，但不能保證代理具備真正獨立的專業、可靠共識或安全權限。設計者仍需評估通訊成本、錯誤傳播、責任歸屬與人類監督。

## 思與行
* 只有在任務可自然拆分、各角色能獨立產出且協作有明確收益時，才採用多代理。
* 把每個子代理限定為一個輸入／輸出契約，避免彼此無限對話。
* 對多代理系統測量協作增益是否大於 token、延遲、成本與錯誤傳播。

## 參考
* Wu et al., COLM 2024, [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://www.microsoft.com/en-us/research/publication/autogen-enabling-next-gen-llm-applications-via-multi-agent-conversation-framework/)。
* 延伸：[[多代理協作需要獨立證據與結構化異議]]、[[多代理數量增加不等於集體智慧增加]]。
* 本書導讀：[[AI_agent]]。
