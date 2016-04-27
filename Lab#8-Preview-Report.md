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
* GPIO and I2C


**Introduction**
* GPIO : 
  (General Purpose I/O)，利用暫存器來選擇功能，接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入(GPI)或通用輸出 
  (GPO)或通用輸入與輸出(GPIO)，如當clk generator，chip select等。

* I2C : 
  內部整合電路(Inter-Integrated Circuit)，一種串列通訊匯流排。應用在board-to-board，因此不能應用到長距離裝置的通訊。不過，I2C bus 
  可以被應用在各種控制架構上，如系統管理匯流排(System Management Bus, SMBus)、電源管理匯流排(Power Management Bus, PMBus)、智慧 
  平台管理介面(Intelligent Platform Management Interface, IPMI)、顯示數據通道(Display Data Channel, DDC)、先進電信運算架構
  (Advanced Telecom Computing Architecture, ATCA)。
  I2C使用一個7位元長度的位址空間但保留了16個位址，所以在一組匯流排最多可和112個節點通訊。而新一代的I2C匯流排可以和更多的節點(支援10 
  位元長度的位址空間)以更快的速率通訊：快速模式(400 Kbit/s)、高速模式(3.4 Mbit/s)。

**Related parts of our lab**
* 在實驗中，在板子操作PIN腳的控制與管理，以延伸之後對GPIO控制其他裝置連接與控制。

**Questions about the topic or our lab**

無 