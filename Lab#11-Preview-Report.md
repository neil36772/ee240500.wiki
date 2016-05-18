**Topics**
* Short range and low power wireless protocols (e.g., zigbee)



**Introduction**
* Zigbee : 
又稱紫峰，是一種低速短距離傳輸的無線網路協定，底層是採用IEEE 802.15.4標準規範的媒體存取層與實體層。主要特色有低速、低耗電、低成本、支援大量網路節點、支援多種網路拓撲、低複雜度、快速、可靠、安全。當一個ZigBee網路節點被移除或是斷訊，其周遭的ZigBee裝置能夠透過ZigZag(蜿蜒曲折)的傳輸方式、如同大黃蜂那樣的連接到其目的地。

    <參考資料 : 智慧家庭的物聯網連接：論ZigBee技術與應用 http://www.digitimes.com.tw/tw/iot/shwnws.asp?cnlid=15&id=0000404545_GT441V4R5OQLKZ4RU2UI0#ixzz48zDQ2ESV >

* IEEE 802.15.4協定 : 
工作群組為低速率無線個人區域網(WPAN:Wireless Personal Area Network)制定的標準。802.15.4標準定義了在個人區域網中通過射頻方式在裝置間進行互連的方式與協定，該標準使用避免衝突的載波監聽多址接入以方式作為媒體存取機制，同時支援星型與對等型拓撲結構。

**Related parts of our lab**
* 在實驗中，透過XBee(Zigbee protocol)使得板子與Propeller板子間傳遞訊息無須透過傳輸線。

**Questions about the topic or our lab**

無
***

**Topics**
* AT commands


**Introduction**
* AT commands : 
海斯命令集(Hayes command set；AT command set)，由許多短的字串組成長的命令，用於代表撥號、掛號以及改變通訊參數的動作，原本是為了海斯智慧300數據機所開發的一種命令語言。其命令可分為四種如下:

   1.基本指令集：一個大寫字元跟著一個數值

   2.延伸指令集：一個"&"以及一個大寫字元跟著一個數值，這是基本指令集的延伸

   3.特殊指令集：通常用一個倒斜線（"\"）或一個百分比符號（"%"）

   4.暫存器指令集：Sr＝n 其中 r 代表是暫存器的編號，n代表是要指定給暫存器的數值

**Related parts of our lab**
* 我們將使用AT commands在boe-bot上進行基本配置。

**Questions about the topic or our lab**

無