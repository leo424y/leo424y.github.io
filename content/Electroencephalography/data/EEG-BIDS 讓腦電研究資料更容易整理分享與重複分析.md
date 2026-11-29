EEG-BIDS 是 Brain Imaging Data Structure（BIDS）為 EEG 制定的資料組織規範，透過一致的目錄結構、檔名、JSON metadata 與 TSV 表格，記錄受試者、任務、電極、通道與事件資訊。其目的在於降低不同實驗室資料格式不一致造成的障礙，促進資料搜尋、互通、重用與自動化流程。

BIDS 是資料結構標準，不會自動保證資料品質、分析正確或可公開存取；研究者仍須提供完整 metadata、適當同意與資料治理。標準化也不代表原始資料必須無限制開放，敏感神經資料仍需要分級存取與用途限制。

## 思與行
* 建立自己的研究資料夾時，先採用 BIDS 的可讀命名與 metadata 思維，減少日後無法追溯的檔案。
* 將資料可重用性與 [[神經資料需要目的限制與知情同意]] 一起思考；開放科學與隱私保護必須同時設計。

## 參考
* Pernet et al. (2019). [EEG-BIDS, an extension to the brain imaging data structure for electroencephalography](https://doi.org/10.1038/s41597-019-0104-8)。
* [BIDS 官方文件](https://bids.neuroimaging.io/)。
