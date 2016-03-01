**Topics**
* Cross-compiler tool chains
* CMake

**Introduction**
* Cross-compiler tool chains:
  一種在ARM指令系統上用來編譯不同程式(如:kernel、應用裝置和libraries)的編譯器，不同於常見的native toolchain，在於cross-compiler 
  toolchain能夠在工作站上運作並產生code給目標。
* 步驟:

 (1)從Codesourcery安裝cross-compiler並測試是否運作

 (2)利用重新編譯kernel來增加或改變功能以及drivers。通常當增加新的硬體、改變網路連線或是用不同的文件系統的時候，我們需要重新配置
    kernel。(menuconfig是一個用來幫助kernel配置設定的console program)

 (3)修改root filesystem。Mount the ext3 image file並編譯/安裝OpenCV在extracted rootfs目錄裡，最後進行測試。

 (4)測試新的kernel和rootfs