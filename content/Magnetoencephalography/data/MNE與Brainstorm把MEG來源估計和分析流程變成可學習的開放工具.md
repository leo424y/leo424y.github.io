MNE 是一套用於 MEG 與 EEG 的開源分析軟體。Gramfort 等人 2013 年發表的論文描述其涵蓋資料前處理、最低範數來源估計、時間頻率分析、統計分析與功能連結估計等能力。Brainstorm 則提供圖形化分析環境與來源估計教學，清楚說明從少量感測器資料估算大量腦內來源是一個欠定的逆問題，並介紹最低範數、波束形成與偶極子模型等方法。

這些工具的重要性在於降低方法學入門門檻、促進分析流程透明化與重現。不過軟體的預設值不會替研究者作出正確的科學假設；使用者仍需理解參考資料、濾波、噪音協方差、頭部模型、來源空間與統計比較的意義。

## 思與行
* 先用教學資料完成一遍完整流程，再針對自己的問題理解每一步的假設，而不是直接複製程式碼。
* 在研究筆記中保存軟體名稱、版本、參數與環境設定。
* 比較不同來源估計法時，使用模擬資料或已知真值的資料，檢查方法在不同訊噪比與來源配置下的表現。

## 參考
* Gramfort, A. et al. (2014). *MNE software for processing MEG and EEG data*. NeuroImage, 86, 446–460. https://doi.org/10.1016/j.neuroimage.2013.10.027
* 免費全文：https://pmc.ncbi.nlm.nih.gov/articles/PMC3930851/
* Brainstorm Source Estimation Tutorial：https://neuroimage.usc.edu/brainstorm/Tutorials/SourceEstimation
* 延伸：[[腦磁圖的逆問題必須依賴先驗假設才能求解]]、[[開放資料與標準化能降低MEG研究的重現門檻]]。
