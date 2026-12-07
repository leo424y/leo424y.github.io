Mike Burrows 的 OSDI 2006 論文介紹 Google 的 Chubby lock service，提供粗粒度鎖與可靠但低流量的儲存服務，供鬆耦合分散式系統協調使用。作者特別強調設計目標偏向可用性與可靠性，而非追求最高吞吐量，並以實際運作經驗修正原先設計。

Chubby 提醒我們，即使服務已經鬆耦合，仍會需要鎖、租約、領導者選舉或協調儲存等原語；然而協調服務本身也會成為需要維護的關鍵基礎設施。

## 思與行
* 讀取原始來源時，區分研究結果、產品文件與企業經驗分享；記錄其版本、時間與適用場景。
* 把可移植的設計原則與特定產品的實作細節分開，避免將產品特性誤當成普遍定律。

## 參考
* 來源：
* [https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/](https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/)
* [https://www.usenix.org/legacy/event/osdi06/tech/full_papers/burrows/burrows_html/index.html](https://www.usenix.org/legacy/event/osdi06/tech/full_papers/burrows/burrows_html/index.html)
* 證據界線：同儕審查的 OSDI 論文，代表早期大型分散式系統經驗；不應將粗粒度鎖直接套用到所有現代協調問題。
* 延伸卡片：
* [[note/中央協調提升可見性卻可能形成瓶頸]]
* [[note/一致性與可用性是編排平台的核心取捨]]
* [[term/控制平面]]
* 全書導讀：[[Orchestration_(computing)]]
