Model Context Protocol（MCP）是一套讓 AI 應用連接外部資料與工具的開放協定。它規範客戶端與伺服器如何交換能力與請求，常見能力包括 tools、resources 與 prompts。MCP 的定位是連接模型應用與上下文／工具提供者，而不是替代理決定任務目標、工作流程或權限政策。2026-07-28 版本公告指出，規格持續調整協定核心、請求往返、路由、授權與擴充機制；實作應固定版本並追蹤變更。

MCP 降低整合成本，但不會自動使工具安全。伺服器端仍須檢查身份、權限、輸入、輸出及資料範圍，呼叫端也需要使用者同意與稽核。

## 思與行
* 對每個 MCP server 建立工具清單、資料範圍、權限等級、憑證管理與維護責任人。
* 將唯讀查詢、資料修改、對外傳訊與金錢／帳號操作分級。
* 在更新規格或伺服器之前執行相容性與安全測試。

## 參考
* 官方文件：[Model Context Protocol](https://modelcontextprotocol.io/)。
* 規格發布說明：[The 2026-07-28 Specification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/blog/content/posts/2026-07-28-spec-ga/index.md)。
* 授權規格：[MCP Authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)。
* 延伸：[[MCP與A2A解決不同層次的互通問題]]、[[工具介面是代理能力的一部分]]。
* 本書導讀：[[AI_agent]]。
