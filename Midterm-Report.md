**安全警示器**

1. 用途：
   
   主要用來記錄、注意家中老年人的安全與突發狀況，避免突來的意外而沒有及時的提供幫助
2. 器材：
   
   Nitrogen6x板 --- 3D加速度計(MMA7660FC sensors)、攝影機、speaker
3. 操作：
   
   在client端上能夠觀看板子上蒐集的各種資料，利用HTML5將蒐集到的資料展示出來

![]("https://assets-cdn.github.com/images/modules/commit/trans_bg.gif")

4. Setup : 

   首先建立好一個rootfs並架設好NFS，最後按照步驟設定三軸加速計(MMA7660FC sensors)並以html5於網頁上以圖表的格式顯示接收到的資料，而當 
   數值超過一定的加速度時，網頁上會自動跳出寄信的選項。
