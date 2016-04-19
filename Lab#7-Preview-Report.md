**Topics**
* Source code debugger


**Introduction**
* GDB(GNU Debuger) : 
  在GNU軟體系統中的具有移攜性之標準的debugger，能夠支援C,objective C,C++,Fortran,Pascal,Ada等等語言，且能針對電腦程式的執行進行追  
  蹤與警告。
* Debugging在建立嵌入式系統中是一個相當重要的事。我們可以利用硬體相關之debugging的處理器(CoreSight in ARM processors)來幫忙除錯過 
  程。而這些硬體能夠直接透過在遠端host上的debugger幫助kernel的建立或操作。

**Related parts of our lab**
* 先於Linux host上利用GDB除錯，接著會到板子上再操作一次，最後還會透過遠端server進行除錯。

**Questions about the topic or our lab**

無 

***

**Topics**
* System emulator (e.g., QEMU)


**Introduction**
* emulator : 
 模擬器或稱仿真器，其軟體稱為模擬軟體，是指主要透過軟體模擬硬體處理器的功能和指令系統的程式使電腦或者其他多媒體平台（掌上電腦，手機） 
 能夠執行其他平台上的軟體。任何操作環境原則上可以模擬任何其他的操作環境。 (->資料來源:維基百科)

* QEMU : 
  一套模擬處理器的自由軟體，具有高速度和跨平台的特性，主要以User mode和System mode來運作。QEMU能啟動那些為不同中央處理器編譯的Linux程式；QEMU能模擬整個電腦系統，包括中央處理器及其他週邊裝置。(->資料來源:維基百科)

  
**Related parts of our lab**
* 使用QEMU模擬器來模擬其他硬體環境且透過遠端執行GDB serverd除錯，最後使用OProfile以觀察效能。

**Questions about the topic or our lab**

無 