Anthropic 於 2023 年發表的研究以 dictionary learning 將小型 Transformer 的神經元活動分解成較容易辨識的特徵，指出單一神經元未必是理解模型的合適單位；線性組合形成的 feature 可能更能呈現模型內部表示。2024 年的後續工作進一步報告在 Claude Sonnet 中辨識數百萬個概念特徵。這類機制可解釋性研究，試圖從模型內部找出表徵與計算結構，不同於單純事後為輸出產生一段自然語言理由；然而「能辨識某個特徵」仍不等於完整理解模型，更不等於證明模型在所有上下文中都以該特徵運作。

## 思與行
* 把 feature discovery、feature validation、causal intervention 與行為驗證分開記錄。
* 不將研究團隊展示的少數特徵直接外推到模型所有層、所有任務或所有版本。
* 建立可重複的特徵字典與反例測試，檢查同一特徵是否多義、重疊或隨上下文改變。

## 參考
* 文獻：Anthropic，〈Towards Monosemanticity: Decomposing Language Models With Dictionary Learning〉，2023-10-05。[研究文章](https://www.anthropic.com/research/towards-monosemanticity-decomposing-language-models-with-dictionary-learning)
* 延伸：Anthropic，〈Mapping the Mind of a Large Language Model〉，2024-05-21。[研究文章](https://www.anthropic.com/research/mapping-mind-language-model)
* 延伸：[[data/OpenAI以語言模型自動產生神經元行為解釋|OpenAI 以語言模型自動產生神經元行為解釋]]、[[note/機制可解釋性提供內部線索但不等於完整理解|機制可解釋性提供內部線索但不等於完整理解]]。
* 概念：[[Mechanistic interpretability]]、[[Sparse autoencoder]]、[[Polysemanticity]]。

本卡所屬主題導讀：[[Explainable_artificial_intelligence]]。
