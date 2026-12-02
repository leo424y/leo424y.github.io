Sundararajan、Taly 與 Yan 提出 Integrated Gradients，為深度神經網路輸入特徵歸因建立兩項規範性條件：Sensitivity 與 Implementation Invariance。方法沿著基準輸入至實際輸入的路徑積分梯度，估計各輸入維度對輸出的貢獻。它不需修改原模型，可用於影像、文字與化學資料等任務。這項研究的重要性不只在提出一種演算法，也示範了歸因方法可以接受公理化檢驗；不過基準輸入與路徑選擇仍是解釋設定的一部分，且歸因依然不等於因果證明。

## 思與行
* 選定基準輸入時，說明它代表的語意及其對歸因結果的影響。
* 以不同基準值、路徑及模型隨機化測試檢查穩健性。
* 不把熱圖「看起來合理」當作解釋正確的證據。

## 參考
* 文獻：Mukund Sundararajan、Ankur Taly、Qiqi Yan，〈Axiomatic Attribution for Deep Networks〉，ICML 2017，PMLR 70:3319–3328。[PMLR](https://proceedings.mlr.press/v70/sundararajan17a.html)
* 延伸：[[data/顯著圖必須通過模型與資料隨機化測試|顯著圖必須通過模型與資料隨機化測試]]、[[note/特徵歸因描述模型關聯而非因果作用|特徵歸因描述模型關聯而非因果作用]]。
* 概念：[[Feature attribution]]、[[Saliency map]]。

本卡所屬主題導讀：[[Explainable_artificial_intelligence]]。
