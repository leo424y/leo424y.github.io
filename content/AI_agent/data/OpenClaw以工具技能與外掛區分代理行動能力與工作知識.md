OpenClaw 文件把能力介面區分為 tools、skills 與 plugins：工具是可被呼叫的行動；Skill 是教代理何時、如何及依什麼流程使用現有工具的指令文件；Plugin 則可增加工具、模型供應者、通道、語音等執行能力。Skill 可用 Markdown 的 SKILL.md 描述流程，並支援載入優先順序與環境條件。官方文件提醒第三方 Skill 應視為不可信程式／內容，啟用前先檢視，並在不可信輸入或高風險工具下使用沙盒。

此模式適合把組織流程轉成可維護的代理工作知識；但 Markdown 指令不是安全邊界，真正的授權必須由工具政策、執行環境與外部系統共同強制。

## 思與行
* 將 Skill 當作可審查的作業手冊：版本控制、維護者、測試案例、變更紀錄及回滾方式不可少。
* 將「允許 Skill 提出操作」與「底層工具允許操作」分開。
* 不直接安裝未審查的社群 Skill；先檢查檔案、依賴、網路存取、檔案權限與憑證需求。

## 參考
* OpenClaw 官方文件：[Capabilities Overview](https://docs.openclaw.ai/tools)。
* [Skills 文件與安全提醒](https://docs.openclaw.ai/tools/skills)。
* 延伸：[[Skill是可版本管理的流程知識而不是權限系統]]、[[社群代理應先建立技能審查與供應鏈治理]]。
* 本書導讀：[[AI_agent]]。
