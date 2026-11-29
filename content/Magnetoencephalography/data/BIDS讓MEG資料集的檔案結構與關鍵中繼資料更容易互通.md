Brain Imaging Data Structure（BIDS）提供跨研究一致的資料夾、檔名與中繼資料慣例。MEG 規格作為 BIDS 的模態延伸之一，並未要求所有儀器原始資料都轉成單一格式；相反地，未處理資料仍應保留儀器原生格式，再以一致的命名與 sidecar JSON 描述製造商、儀器型號、取樣頻率、通道數、記錄長度、任務名稱、頭部定位與數位化頭形等資訊。

這種設計承認 MEG 儀器廠牌與原始格式的差異，同時讓資料集的基本結構可被程式工具辨識。BIDS 不會替研究者解決來源定位或統計方法問題，但能減少資料交接、批次處理與跨實驗室合作時的摩擦。

## 思與行
* 任何 MEG 研究專案在開始分析前，先確認資料是否具有清楚的受試者、任務、run、通道與事件標記資訊。
* 將實驗設定和資料版本視為研究結果的一部分，避免只保存最終腦圖而丟失原始訊號與中間步驟。
* 為跨團隊合作建立 BIDS 驗證與版本控管流程。

## 參考
* BIDS Specification：MEG modality：https://bids-specification.readthedocs.io/en/stable/modality-specific-files/magnetoencephalography.html
* BIDS MEG 舊版說明頁（供比對欄位範例）：https://bids-standard.github.io/bids-specification-ignore/src/04-modality-specific-files/02-magnetoencephalography.html
* 延伸：[[開放資料與標準化能降低MEG研究的重現門檻]]、[[MEG資料的可比較性取決於格式與方法透明度]]。
