HTCondor 的 DAGMan 將多個計算工作表示為有向無環圖（DAG），依照節點間的父子依賴決定提交順序。節點可以有前置與後置腳本，支援將工作輸出接到下游輸入，也能重複執行相同工作流程。DAGMan 本身是 HTCondor 之上的 meta-scheduler，負責管理一組作業的依賴與復原。

科學運算場景常有大型、長時間、可重複的計算流程；DAG 表達式能讓研究者把「計算依賴」與「工作在哪台機器執行」分開。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://htcondor.readthedocs.io/en/main/automated-workflows/](https://htcondor.readthedocs.io/en/main/automated-workflows/)
* [https://htcondor.readthedocs.io/en/main/automated-workflows/dagman-introduction.html](https://htcondor.readthedocs.io/en/main/automated-workflows/dagman-introduction.html)
* 證據界線：官方技術手冊，反映 HTCondor 的具體操作模型；DAG 並不能表達所有循環或任意動態控制流。
* 延伸卡片：
* [[note/DAG讓任務依賴可以被檢查與重用]]
* [[term/有向無環圖]]
* [[term/工作流程]]
* 全書導讀：[[Orchestration_(computing)]]
