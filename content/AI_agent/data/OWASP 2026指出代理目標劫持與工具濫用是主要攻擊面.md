OWASP GenAI Security Project 的 Agentic Applications Top 10（2026）將 Agent 系統的風險整理為專門的威脅類型。例如 ASI01 Agent Goal Hijack 指出，攻擊者可能透過提示、外部資料、工具回傳、偽造的代理訊息或受污染資料改變代理目標與行動路徑；ASI02 Tool Misuse and Exploitation 則聚焦代理在合法權限內不當使用工具，造成資料外洩、工作流程劫持或破壞性操作。這些風險與一般聊天機器人的輸出錯誤不同，因為代理可能連續採取外部行動。

OWASP 的安全建議包括最小權限、輸入與外部資料驗證、人類介入高風險操作、記憶隔離、速率與成本限制、結構化輸出、沙盒與持續對抗測試。

## 思與行
* 將所有外部網頁、電子郵件、文件及工具回傳都視為不可信資料，而非高優先級指令。
* 把決策與執行分開：代理可提出刪除、付款或發送訊息的建議，但真正執行須由獨立授權層檢查。
* 建立攻擊測試：提示注入、記憶投毒、權限提升、遞迴工具呼叫、資料外洩及供應鏈風險。

## 參考
* [OWASP Top 10 for Agentic Applications 2026：ASI01 Agent Goal Hijack](https://genai.owasp.org/agentic-applications-2026/asi01-agent-goal-hijack/)。
* [ASI02 Tool Misuse and Exploitation](https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/)。
* [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)。
* 延伸：[[代理安全應把資料內容與指令權限分開]]、[[最小權限比模型自我約束更可靠]]。
* 本書導讀：[[AI_agent]]。
