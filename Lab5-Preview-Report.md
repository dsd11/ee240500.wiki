# Lab5 Preview Report
###Topics

* Accelerometers
* Web framework like ruby on rails, django, etc.


### Introduction Accelerometers
* **Introduction**


加速規可能是最簡單的微機電系統，有時只由一個懸臂和一個重鎚組成，利用撓曲和電路來測量加速度。微機電加速規可以測量幾千個G的幅度，單軸、二軸、三軸都可以。將加速規運用在定位的估算上的研究也正在進行。全球定位系統必須接收到衛星訊號才能使用，如果裝置進到坑道內，就可以利用加速規來推斷位置。---資料來源：微積百科



* **Related parts of our lab**


lab中三軸加速器FRDM-KL25Z連接到Nitrogen6x，並在PC上讀取測量到的資料。




* **Questions about the topic or our lab**


無




###Introduce Web framework like ruby on rails, django, etc.
* **Introduction**  

Web應用框架（Web application framework）是一種電腦軟體框架，用來支援動態網站、網路應用程式及網路服務的開發。這種框架有助於減輕網頁開發時共通性活動的工作負荷，例如許多框架提供資料庫存取介面、標準樣板以及會話管理等，可提昇程式碼的可再用性。---資料來源：維積百科


近年來隨著Web 2.0和雲端風潮帶來越來越多的Web應用程式開發需求，網站軟體的規模開始增加，需要加入更多的商業邏輯和功能，這樣的開發方式，導致了整個專案的結構變得十分混雜，不利於團隊合作開發。要接手維護這樣的網站，常常會不知道如何閱讀及修改起，因為所有的商務邏輯與HTML混雜在一起，不同人開發就有不同的程式架構，缺乏程式文件是常有的事情，也不容易進行測試。於是我們有了Web開發框架的需求，引入完整的物件導向觀念和技術。而所謂的框架就是制定好了一套規範和慣例，讓開發者在該架構下來進行開發。


Ruby on Rails是使用 Ruby 這套開放原始碼、物件導向程式語言所開發的 Web 開發框架，主要用於開發資料庫網站應用程式。Rails 是一套專業的開發框架，採用了 MVC模式、內建支援單元測試和整合測試、支援 Ajax 和 RESTful 介面、ORM 機制，以及支援各種最新的業界標準像是HTML5、JQuery 等等功能。它的設計目標是只要開發者熟悉它的慣例，它就可以讓網站開發變的非常容易。而相對於其他程式語言和框架，Rails 可以讓你用更少的程式碼達成更多的功能，它甚至讓網站開發變得更有趣。


Rails 的哲學包括以下指導原則：


• 不要重複自己 (DRY: Don’t Repeat Yourself ) – 撰寫出重複的程式碼是件壞事


• 慣例勝於設定 (Convention Over Configuration) – Rails 會預設各種好的設定跟慣例，而不是要求你設定每一個細節到設定檔中。


• REST 是網站應用程式的最佳模式 – 使用 Resources 和標準的 HTTP verbs(動詞) 來組織


---資料來源：Ruby on Rails 實戰聖經


Django 是一個用 Python 所寫的高階網頁框架，它可以讓人快速的開發實用又乾淨的網頁。Django 原是兩年前因應某一個線上新聞網站的運作開發而成的，它的設計主要是為了能處理密集的新聞資料，以及讓網站開發者可以在最短的時間內看到網站開發的內容。Django 最重要就是可以讓你快速開發一個高效能及精緻的網站。


---資料來源：OpenFoundry 作者：陳炯廷


* **Related parts of our lab**  
在實驗中，我們在板子上架http servers，把三軸加速感測器的資料傳到網路上繪製成圖表，並用動態網頁的方式讓圖表不斷更新。



* **Questions about the topic or our lab**


無
