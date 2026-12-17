加拿大網路安全中心的代理式 AI 採用指引，針對會規劃步驟、調用工具並執行操作的代理人，建議由設計者或營運者預先決定哪些行動需要人工核准，不應把核准門檻交由代理人自行判定。高影響或難以逆轉的操作（例如刪除重要資料、變更系統設定或網路對外連線）應設人工審查；刪除日誌與稽核資料也應受到特別限制。指引並提醒要防範核准疲勞、檢查權限越界，並保存提示、工具呼叫、執行軌跡及稽核紀錄。

## 思與行
* 先分類代理人可執行的讀取、草擬、修改、發布、付款、刪除等操作，再決定自動化程度。
* 對付款、對外發布、權限變更與刪除資料採取雙重確認或事前批准。
* 建立一鍵撤權、事故隔離與日誌保全程序；參照[[代理人權限必須可撤銷且行動必須可逆]]。

## 參考
* 官方指引：[Canadian Centre for Cyber Security — Careful adoption of agentic AI](https://www.cyber.gc.ca/en/guidance/careful-adoption-agentic-ai)（2026）。
* 澳洲政府同類指引：[Australian Cyber Security Centre — Careful adoption of agentic AI services](https://www.cyber.gov.au/publication/careful-adoption-of-agentic-ai-services)。
* 延伸依據：[[歐盟AI法第十四條要求高風險系統提供可理解可介入的監督能力]]、[[高風險操作必須採取分級授權與事前核准]]。
* 本書導讀：[[Human_Agency_and_Democratic_Control_of_AI_Agents]]。
