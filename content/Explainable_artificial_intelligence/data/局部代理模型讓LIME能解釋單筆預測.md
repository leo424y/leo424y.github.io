Ribeiro、Singh 與 Guestrin 提出的 LIME（Local Interpretable Model-agnostic Explanations），在待解釋樣本附近擾動輸入，再以簡單、可理解的代理模型近似黑箱模型在該局部區域的行為。它回答的是「對這一筆輸入而言，哪些特徵影響了模型輸出」，而不是提供整個模型的完整說明。LIME 的價值在於模型無關、可跨分類器使用，並把解釋連回模型除錯、模型選擇及使用者判斷；限制則是結果依賴擾動方式、距離定義、取樣與局部近似品質。

## 思與行
* 檢查局部代理模型在不同擾動種子、距離尺度和特徵表示下是否穩定。
* 清楚標示解釋範圍是單一個案附近，不要讓局部結果被誤讀為模型全域規則。
* 對文字、影像或表格資料，分別定義合理的擾動方式，避免產生不可能的輸入。

## 參考
* 文獻：Marco Tulio Ribeiro、Sameer Singh、Carlos Guestrin，〈“Why Should I Trust You?” Explaining the Predictions of Any Classifier〉，KDD 2016。[DOI](https://doi.org/10.1145/2939672.2939778)；[作者提供的論文頁](https://www.kdd.org/kdd2016/subtopic/view/why-should-i-trust-you-explaining-the-predictions-of-any-classifier)
* 延伸：[[data/SHAP以Shapley值統一特徵歸因框架|SHAP 以 Shapley 值統一特徵歸因框架]]、[[note/局部解釋不能代替模型全貌|局部解釋不能代替模型全貌]]。
* 概念：[[LIME]]、[[Local explanation]]、[[Surrogate model]]。

本卡所屬主題導讀：[[Explainable_artificial_intelligence]]。
