**Topics**

* Network file systems (do not limited to NFS only)

**Introduction**

* NFS (Network File System) :
透過網路使檔案能夠透過其他NFS用戶端利用掛載的方式，至NFS伺服器分享的目錄以下所有檔案，並進行傳輸。

* RPC (Remote Procedure Call) : 
遠端程序呼叫，由於預設NFS用來傳輸的埠口是隨機選擇小於 1024 以下的埠口來使用，所以需要RPC來指定對應的port number給用戶端，使其連上正確的埠口。

* 當NFS伺服器進行檔案系統的分享時會有權限的問題產生。因此，NFS伺服器的啟動需要至少兩個RPC daemons來管理是否能夠登入以及用戶端能夠取得的權限。(rpc.nfsd : 管理用戶端是否能夠使用伺服器檔案系統掛載資訊；rpc.mountd : 管理是否取得使用NFS檔案系統的權限)

**Related parts of our lab**

1. 目錄的建立。

2. 在host上安裝NFS server。這將讓輸出一個目錄/mnt/rfs並被Nitrogen6X mounted。

3. 把一個NFS的目錄當成Nitrogen6X的root file system。這麼做能夠避免繁複的準備rootfs檔案並不用受限於嵌入式面板上flash的大小限制。 

4.  利用NFS在板上boot Nitrogen6X。

5.  利用gstreamer (gst-launch)去控制鏡頭，並將影像透過ethernet傳回host。

**Questions about the topic or our lab**

無