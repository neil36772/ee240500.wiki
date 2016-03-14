**Topics**

* Accelerometers


**Introduction**

* 能夠測量加速力的機電裝置。這種力可以是靜態的力，例如持續作用的重力；可使是動態的力，如許多移動的設備以及感應或振動的運動。

* 利用壓電效應和電容感應的原理來運作 : 

  利用這些微小晶體結構由於加速之力而造成的壓力進而造成電壓，並由加速器轉換為速度與方向；電容加速度計利用測量鄰近微小結構由於加速度力而
  改變電容的特性，進而轉為電壓。

* 本實驗將利用Freescale的FRDM-KL25Z地微控制板操作實驗。FRDM-KL25Z上安裝著3D加速計、觸控感應和RGB LED燈，而我們將透過host上的序列介 
  面蒐集由感應器於板上取得的資料。


**Related parts of our lab**

* 以Nitrogen6X的板為基礎建立一個平台並以感應取得資料，而這個平台包括一個有3D加速度計的微控板(FRDM-KL25Z)、觸控感應、http servers、   
  一個能夠取得感應資料的程式，以及一個可以表現資料的動態網頁。

**Topics**

* Web framework like ruby on rails, django, etc.


**Introduction**

* Web framework : 
  
  建構於Web的應用程式上執行的框架，能夠支援動態網站、網路應用程式及網路服務的開發。

* Ruby on Rails : 

  一套非常有生產力、維護性高、容易佈署的Web開發框架。

* Django : 

  一個由Python寫來開發原始碼的Web framework使得開發複雜、資料庫驅動的網站變得簡單。

* HTML : 
  
  一種被瀏覽器用來描述內容以及網頁結構的語言。

* Web server : 

  一種負責傳送HTML給瀏覽器的應用程式。

* HTTP : 

  瀏覽器利用HTTP protocol(基於request-response model而建立的程式設計，是一種資料形式以及能通信兩端的步驟順序)下載web server。

**Related parts of our lab**

* 利用簡單的程式介面(建立於虛擬USB序列或RS-232)在Nitrogen6X蒐集感應的資料以及在Nitrogen6X與host Linux傳遞資訊。最後利用AJAX/HTML5
  將取得的資料表現出來。 

**Questions about the topic or our lab**

* AJAX/HTML5是什麼?
