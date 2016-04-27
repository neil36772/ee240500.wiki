**Topics**
* Linux device driver


**Introduction**
* Device driver : 
  驅動程式，介於實體設備與程式間的橋樑，能利用主機板上的匯流排(bus)或其它溝通子系統(subsystem)與硬體形成連接的機制。而它是kernel的 
  一部分，user program可以透過driver來使用實體設備。Driver大致可以分為Block Device Driver和Character Device Driver，前者每次會
  傳輸固定的資料量，而後者的資料量則不需固定。而Linux下的裝置有三種基本類型：字元裝置，塊裝置和網路介面。

**Related parts of our lab**
* 利用scull(Simple Character Utility for Loading Localities)在linux中進行編譯之後，再到版子上做測試。

**Questions about the topic or our lab**

無

***

**Topics**
* GPIO : 
（General Purpose I/O），利用暫存器來選擇功能，接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出
（GPIO），如當clk generator, chip select等。

*  I2C


**Introduction**


**Related parts of our lab**


**Questions about the topic or our lab**