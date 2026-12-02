OpenAI 在 2023 年研究中使用 GPT-4，依據 GPT-2 神經元的高活化樣本產生自然語言解釋，再使用模型評分解釋是否能預測神經元活化。團隊公開了神經元解釋資料集與評分。研究者也明確指出，方法描述的是神經元對輸入的行為關聯，並未解釋產生該行為的內部機制；即使解釋分數高，也可能在分布外文本失效。這是以模型輔助模型解釋的早期代表工作，也清楚呈現自動化解釋的尺度優勢與語意過度概括風險。

## 思與行
* 將自動生成的解釋視為待驗證假說，不視為模型內部事實。
* 用未參與解釋生成的測試樣本評估解釋預測能力，並加入分布外與反例測試。
* 比較自然語言可讀性、預測忠實度與可干預性，避免只追求看起來合理的敘述。

## 參考
* 文獻：Steven Bills 等，〈Language Models Can Explain Neurons in Language Models〉，OpenAI，2023-05-09。[研究文章與資料](https://openai.com/index/language-models-can-explain-neurons-in-language-models/)；[論文](https://openaipublic.blob.core.windows.net/neuron-explainer/paper/index.html)
* 延伸：[[data/Anthropic以稀疏特徵分解探索大型語言模型內部表徵|Anthropic 的稀疏特徵研究]]、[[note/自動生成的解釋應被當成待驗證假說|自動生成的解釋應被當成待驗證假說]]。
* 概念：[[Mechanistic interpretability]]、[[Faithfulness]]。

本卡所屬主題導讀：[[Explainable_artificial_intelligence]]。
