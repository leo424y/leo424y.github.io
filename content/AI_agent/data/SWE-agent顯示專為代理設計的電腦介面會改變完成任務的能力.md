SWE-agent 研究提出，語言模型代理如同新的軟體使用者，需要為其設計合適的電腦介面。研究設計專用 Agent-Computer Interface，協助代理瀏覽程式碼庫、編輯檔案、執行測試與程式，並在 SWE-bench 等軟體工程任務評估。這項工作的重要洞見是：代理表現不只取決於模型，也取決於它如何看見、定位與操作環境。

論文報告的基準成績受模型版本與測試設定限制，不宜視為當前所有程式代理的通用水準。

## 思與行
* 給代理清晰、結構化、可回饋的工具，而不是只暴露大量文字命令。
* 為每項操作設計可預期結果與錯誤回報，例如檔案差異、測試結果與提交狀態。
* 在社群平台設計 API 時優先提供窄功能、明確 schema 與撤銷能力。

## 參考
* Yang et al., NeurIPS 2024, [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://papers.nips.cc/paper_files/paper/2024/hash/5a7c947568c1b1328ccc5230172e1e7c-Abstract-Conference.html)。
* 延伸：[[工具介面是代理能力的一部分]]。
* 本書導讀：[[AI_agent]]。
