Model Context Protocol（MCP）規格定義伺服器如何向 AI 應用公開可呼叫工具，工具需有名稱與描述其輸入的 schema。規格也強調工具呼叫的使用者互動與安全考量：應讓使用者知道模型可呼叫哪些工具，並在適當情況下提供拒絕或核准工具呼叫的能力。

MCP 解決的是工具與上下文整合介面，不會自動替應用完成身分驗證、權限判斷、資料最小化或高風險副作用核准；這些仍是整體編排系統的責任。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://modelcontextprotocol.io/specification/2025-06-18/server/tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
* [https://github.com/modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol)
* 證據界線：官方規格文件，協定版本會更新；工具的安全性取決於主機應用與伺服器實作，不能只依賴協定本身。
* 延伸卡片：
* [[note/MCP 與 A2A 分別處理工具整合與代理者互通]]
* [[note/人類核准應設在不可逆與高影響操作之前]]
* [[term/Model Context Protocol]]
* 全書導讀：[[Orchestration_(computing)]]
