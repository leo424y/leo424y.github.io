WHO 的臨床文件說明，ICD-11 的 Foundation 是底層臨床概念知識庫，概念可以具有多個父節點與同義詞；MMS（Mortality and Morbidity Statistics）則是從 Foundation 衍生的線性化統計分類，作為死亡與疾病統計的目錄。臨床記錄可以保留較細緻的概念，統計報告再依選定的 linearization 聚合。這個結構避免把世界上所有健康概念硬塞進一份互斥且單一路徑的統計清單。

因此，搜尋結果出現在 Foundation 並不代表它一定是可直接用於 MMS 統計報表的有效代碼；操作時必須辨識目前使用的是哪個分類層。

## 思與行
* 遇到 ICD-11 瀏覽器搜尋結果時，先確認結果是 Foundation entity、MMS code，還是單純的分組節點。
* 設計資料庫欄位時，把原始臨床概念、統計分類代碼與版本分開儲存。
* 以[[ICD-11知識架構與使用場景概念地圖]]作為本書的起點，再閱讀[[後組配讓ICD-11能以多個代碼表達臨床細節]]。

## 參考
* 延伸脈絡：[[統計可比性必須與臨床個別性一起設計]]。
* 延伸脈絡：[[統計分類必須保留未知與其他類別以免製造虛假的確定性]]。
* 延伸脈絡：[[ICD-11是健康資料基礎設施而非單純疾病名錄]]。
* 本書導讀：[[ICD-11]]。
* WHO，[Clinician Documentation Hub](https://www.who.int/standards/classifications/clinician-documentation-hub)。
* WHO，[WHO Family of International Classifications](https://www.who.int/standards/classifications/icf)。
* 延伸：[[Foundation]]、[[MMS]]、[[線性化]]。
