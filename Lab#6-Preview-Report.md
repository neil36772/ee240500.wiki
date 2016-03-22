**Topics**
* Root file system build tools (do not limited to Linux or Yocto)

**Introduction**
* Git : 
  在軟體開發中，一個強調速度的分散式版本控制以及原始碼管理的系統。另外，Git的工作目錄是一種全面性的資料庫，它具有儲存完整的歷史和全面的 
  追蹤能力，而且重要的是他不需要在相同的網路系統下工作。

* Repo : 
  一個Google建立於Git之上以用來管理Git資料庫、調整控制系統和自動化部分Android開發的作業。Repo指令是一種能夠適用於各種開發系統的 
  Python script。

* BitBake : 
  一種編譯工具，與make不同之處在於它能決定package和package間的相關性、能夠依照所需條件安排package以及決定每一個package的版本及其它 
  屬性。

* The Yocto Project as a BSP provider(開發板支援套件) : 
  利用Yocto能夠延伸出你想要的功能、寫出自己所需的machine配置、新增自己定義的圖案、以及透過Eclipse使用SDK(軟體開發工具包)。
  
**Related parts of our lab**
* 準備一個工作目錄並取得source code(原始碼)。

* 安裝並建立build system以及一些必要的package，讓BitBake能夠使用。

* 建立一個image。

* 準備使用新的kernel和rootfs。

* 新增packages到新的image。

* 建立一個custom layer。

**Questions about the topic or our lab**

無。