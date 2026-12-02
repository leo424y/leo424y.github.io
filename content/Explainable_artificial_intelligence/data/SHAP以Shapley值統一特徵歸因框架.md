SHAP（SHapley Additive exPlanations）以合作賽局理論中的 Shapley value 為基礎，將單筆預測表示為各特徵相對於基準輸出的貢獻加總。Lundberg 與 Lee 將多種加法式特徵歸因方法放進同一框架，並提出一組具有理論性質的解釋方法。SHAP 常見的優點是能以一致形式呈現局部特徵貢獻，也可透過彙整局部結果觀察整體模式；但特徵相關性、背景資料、基準值、特徵依賴假設及計算近似，都會影響解釋結果。

## 思與行
* 報告 SHAP 時同時說明基準資料、解釋器版本、特徵依賴假設與近似方式。
* 不把 SHAP 值直接解讀為因果效果、可操控因素或特徵的內在重要性。
* 若特徵高度相關，應檢查不同背景資料與特徵分組設定是否改變結論。

## 參考
* 文獻：Scott M. Lundberg、Su-In Lee，〈A Unified Approach to Interpreting Model Predictions〉，NeurIPS 2017。[NeurIPS 論文](https://proceedings.neurips.cc/paper_files/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html)
* 延伸：[[data/局部代理模型讓LIME能解釋單筆預測|LIME 的局部代理模型]]、[[note/特徵歸因描述模型關聯而非因果作用|特徵歸因描述模型關聯而非因果作用]]。
* 概念：[[SHAP]]、[[Feature attribution]]、[[Shapley value]]。

本卡所屬主題導讀：[[Explainable_artificial_intelligence]]。
