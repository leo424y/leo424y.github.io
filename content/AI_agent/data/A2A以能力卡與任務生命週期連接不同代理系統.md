Agent2Agent（A2A）是開放的代理互通協定，目標是讓不同框架、語言與供應商所建構的代理彼此發現能力、協商互動形式、交換訊息並管理任務。規格以 Agent Card 描述服務身份、能力、技能、端點與認證要求；Task 則有狀態生命週期，可支援長時間任務、串流更新與需要人類補充輸入的情境。A2A 強調代理可在不公開內部推理或工具實作的情況下協作。

截至本書整理日，官方規格文件標示最新釋出版為 1.0.0。A2A 與 MCP 不相互取代：MCP 偏向代理／模型連接工具與上下文，A2A 偏向獨立代理系統之間的任務協作。

## 思與行
* 為對外提供服務的代理發布最小必要 Agent Card，避免暴露內部機密或不必要資訊。
* 將遠端代理視為外部服務供應者：設定身份驗證、任務範圍、逾時、取消與輸出驗證。
* 跨組織代理合作要有責任歸屬、資料處理協議與事故通報方式。

## 參考
* 官方規格：[A2A Protocol Specification 1.0.0](https://a2a-protocol.org/v1.0.0/specification/)。
* Linux Foundation 專案公告：[A2A project launch](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)。
* 任務生命週期：[Life of a Task](https://github.com/a2aproject/A2A/blob/main/docs/topics/life-of-a-task.md)。
* 延伸：[[MCP與A2A解決不同層次的互通問題]]、[[代理之間的協作需要明確的責任邊界]]。
* 本書導讀：[[AI_agent]]。
