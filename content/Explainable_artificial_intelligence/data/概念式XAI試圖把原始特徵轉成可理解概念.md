2026 年發表於 ACM Computing Surveys 的概念式 XAI 回顧指出，只以原始特徵呈現解釋，未必符合使用者理解世界的方式，因此整理了概念式解釋方法，提出涵蓋九類方法的分類架構，並討論事後概念解釋、以概念為基礎設計的模型、評估資源，以及基礎模型的新興應用。概念式 XAI 的目標，是把像素、token 或數值欄位等低階特徵，轉譯為可辨識的高階概念；但概念標籤是否有效、是否完整，以及模型是否真的依賴該概念，仍需驗證。

## 思與行
* 將概念詞彙與領域專家、受影響者共同建立，而非只由工程團隊命名。
* 檢查概念是否涵蓋模型真正使用的特徵，以及是否因語言或文化背景而產生不同意義。
* 對概念解釋做介入、反事實與穩定性測試，避免只靠語意相似度判斷。

## 參考
* 文獻：〈Concept-based Explainable Artificial Intelligence: A Survey〉，ACM Computing Surveys，2026-09-26。[DOI](https://doi.org/10.1145/3774643)
* 延伸：[[data/Anthropic以稀疏特徵分解探索大型語言模型內部表徵|Anthropic 以稀疏特徵分解探索大型語言模型內部表徵]]、[[note/機制可解釋性提供內部線索但不等於完整理解|高階概念能提升可讀性但仍需要忠實度驗證]]。
* 概念：[[Concept-based XAI]]、[[Concept bottleneck model]]。

本卡所屬主題導讀：[[Explainable_artificial_intelligence]]。
