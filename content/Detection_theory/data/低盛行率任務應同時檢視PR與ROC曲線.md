Jesse Davis 與 Mark Goadrich 在 2006 年 ICML 論文中，正式分析 ROC 曲線與 Precision–Recall（PR）曲線之間的數學關係。作者證明，在 ROC 空間中一條曲線支配另一條曲線，等價於在 PR 空間中也呈現相同支配關係；但兩種圖的呈現重點不同。當正類事件非常稀少時，PR 曲線更直接顯示被標成陽性的案例中有多少真的為陽性，因此常比 ROC 曲線更能揭露警報品質。

ROC 的假陽性率以負類總數為分母；當負類極多時，即使假陽性率看起來很低，絕對誤報數仍可能非常龐大。PR 的 precision 則直接受正類盛行率影響，能讓讀者看見陽性警報中真正值得處置的比例。作者也指出，最佳化 ROC AUC 不保證同時最佳化 PR AUC，兩種指標不可混用。

**來源與研究型態：** Davis, J. & Goadrich, M. (2006), “The Relationship Between Precision-Recall and ROC Curves,” *Proceedings of ICML 2006*, pp. 233–240，DOI: 10.1145/1143844.1143874。屬機器學習方法論論文。

**限制：** PR 曲線的基線與形狀依正類盛行率而變，跨資料集比較時必須同時報告基率與抽樣策略。PR 不能取代 ROC 的所有用途；兩者回答的問題不同。

## 思與行
* 在資安、詐欺、稀有疾病或罕見災害等低基率任務中，同時報告 ROC 與 PR，並加入絕對誤報數。
* 部署前用真實場域的基率重算 precision，而不是沿用平衡資料集的 precision。

## 參考
* 原文：[ACM DOI](https://doi.org/10.1145/1143844.1143874)；[作者提供的 PDF](https://mark.goadrich.com/articles/davisgoadrichpr.pdf)；[Wisconsin 技術報告](https://research.cs.wisc.edu/techreports/viewreport.php?report=1551)。
* 延伸：[[類別不平衡時PR曲線能揭露陽性警報的實際品質]]、[[稀有事件必須用基率推算陽性預測值與警報負荷]]。

全書脈絡與閱讀路徑見 [[Detection_theory]]。
