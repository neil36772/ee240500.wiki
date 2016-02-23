**Topics**

* kermit、U-boot、TFTP、root的介紹
* boot embedded Linux for Nitrogen6X的步驟

**Introduction**

* **kermit** : 代表通訊軟體系列以及網路連接，而且它能夠在大多數的電腦和執行系統上操作。kermit會先執行在主目錄裡初始化檔案(.kermit)的
               命令，所以我們可以輕易地用適當的初始化指令來制定它的行為。

* **U-boot** : 用於ARM Boards的標準啟動程式，首先安裝在板子的快閃記憶體上。在安裝的過程，我們利用imx_usb_loader將板上的U-boot從
               micro SD卡讀/寫一個U-boot binary到快閃記憶體。

* **TFTP** : 一個用來儲存大檔案(kernel and rootfs)的記憶給U-boot的ftp簡單原型。

* **root** : 在全系統的配置、開始/暫停、全系統之檔案與裝置上的操作都需要管理員的帳號，而這個帳號就叫做"root"。

* **Steps**

 (1) Install and start kermit for serial terminal

 (2) Install/Update U-boot to Nitrogen6X

 (3) Setup TFTP Server and boot with Ramdisk

 (4) Install kernel and rootfs to SD card

 (5) Login and configure network for Nitrogen6X

**Related parts of our lab**

利用kernel和rootfs來boot embedded Linux for Nitrogen6X (Freescale imx.6 SoC)。
以下兩種booting的步驟都會先boot into U-boot，並:

(1)利用tftp從host下載kernel和ramdisk rootfs，並且boot into the kernel於DRAM的ramfs partition。

(2)從micro SD card取kernel，並且boot於micro SD card中的檔案系統。

**Questions about the topic or our lab**

無