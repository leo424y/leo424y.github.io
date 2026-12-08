官方安裝文件將 Decidim 描述為建立在 Ruby on Rails 應用程式上的多個 Rails Engines。核心功能以 gems／模組方式提供，部署者可以把在地客製功能放在核心之外，降低升級時直接修改核心程式碼造成的維護成本。Decidim 同時支援自架與容器化部署；實際上線仍須額外規劃反向代理、資料庫、背景工作、郵件、備份、監控與安全更新。

技術模組化不只是工程便利，也關係到地方組織能否保有在地需求，又不被一次性的客製分支綁死。它呼應[[技術架構會承載並分配制度權力]]。版本與部署需求會變動，正式安裝前必須以當期文件核對相容性。

## 思與行

* 優先以官方模組、外掛與獨立擴充實作在地功能，減少直接修改核心。
* 把升級測試、備份還原、資安更新與資料匯出視為民主基礎設施的常態營運，而非上線後才補做。

## 參考

* 官方安裝文件：[Getting started with Decidim](https://docs.decidim.org/en/develop/install/index.html)
* 官方部署文件：[Deploy](https://docs.decidim.org/en/develop/develop/deploy.html)
* 官方設定文件：[Configuring](https://docs.decidim.org/en/develop/configure/index.html)
