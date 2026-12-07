Taichung Gathering Hub 可把每次代理委派設計成一份「任務契約」，避免模糊指令擴大成無限授權。契約記錄目標、委派者、負責代理、資料範圍、可用工具、預算、截止條件、風險等級、需不需要人工批准，以及完成後如何驗收與撤銷。

這能把自然語言需求轉成可以稽核的工作單位，也能讓不同代理透過 A2A 或內部任務佇列協作。

## 思與行
* 建立 `agent_tasks` 資料表：task_id、requester_id、agent_id、scope、permissions、status、risk_level、approval_required、budget_limit、deadline、result_ref。
* 高風險任務採「先草稿、再確認、最後執行」三階段。
* 任何任務都必須有取消狀態、逾時策略與操作紀錄。
* 任務完成時附上證據與未完成項目，避免只有一句「已完成」。

## 參考
* 依據：[[A2A以能力卡與任務生命週期連接不同代理系統]]、[[代理系統應採用與風險相稱的自主程度]]。
* 概念：[[A2A]]、[[Least Privilege]]、[[Observability]]。
* 本書導讀：[[AI_agent]]。
