**Topics**
* Cross-compiler tool chains
* CMake

**Introduction**
* Cross-compiler tool chains:
  一種在ARM指令系統上用來編譯不同程式(如:kernel、應用裝置和libraries)的編譯器，不同於常見的native toolchain，在於cross-compiler 
  toolchain能夠在工作站上運作並產生code給目標。
* 步驟:

 (1)從Codesourcery安裝cross-compiler並測試是否運作

 (2)利用重新編譯kernel來增加或改變功能以及drivers