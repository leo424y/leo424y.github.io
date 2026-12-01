A. N. Tikhonov 於 1963 年發表的工作，將不適定問題的求解轉化為帶有穩定化項的近似問題。典型形式是在資料擬合誤差之外，加入對解的大小或平滑性的懲罰，使數值解不會為了追逐微小雜訊而劇烈震盪。正則化參數控制資料忠實度與解的穩定性之間的取捨。

這項方法的歷史意義，在於它把「不應直接反轉不穩定算子」轉成可以分析、計算及研究收斂性的數學程序。正則化不是免費恢復遺失資訊，而是明確加入額外限制，換取穩定的近似答案。

## 思與行
* 閱讀原始文獻時，注意它處理的是帶有誤差的資料，而非理想、無雜訊的精確觀測。
* 在實作中應同時記錄正則化形式、參數選擇法、資料誤差假設與收斂條件，避免只報告一個參數值。

## 參考
* A. N. Tikhonov, “On the solution of ill-posed problems and the method of regularization,” *Doklady Akademii Nauk SSSR*, 151(3), 501–504 (1963). [Math-Net 原文頁與 PDF](https://www.mathnet.ru/eng/dan/v151/i3/p501)。
* 另見 [Tikhonov, “On the regularization of ill-posed problems” (1963)](https://www.mathnet.ru/eng/dan/v153/i1/p49)。
* 這項方法是 [[正則化]] 的經典形式，也回應 [[不適定問題]] 的穩定性缺口。

本書導讀：[[Inverse_problem]]。
