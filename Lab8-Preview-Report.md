# Lab8 Preview Report
###Topics

* Linux device driver
* GPIO and I2C


### Linux device driver
* **Introduction**

裝置驅動程式（device driver），簡稱驅動程式（driver），是一個允許高階（High level）電腦軟體（computer software）與硬體（hardware）互動的程式，這種程式建立了一個硬體與硬體，或硬體與軟體溝通的介面，經由主機板上的匯流排（bus）或其它溝通子系統（subsystem）與硬體形成連接的機制，這樣的機制使得硬體裝置（device）上的資料交換成為可能。

依據不同的電腦架構與作業系統差異平台，驅動程式可以是8位元（8-bit）、16位元（16-bit）、32位元（32-bit），甚至是最新的64位元（64-bit），這是為了調和作業系統與驅動程式之間的依存關係，例如在Windows 3.11的16位元作業系統時代，大部份的驅動程式都是16位元，到了32位元的Windows XP則大部份是使用32位元驅動程式（微軟提供了Windows Driver Model可實作driver），至於64位元的Linux或是Windows Vista平台上，就必須使用64位元的驅動程式（WDM與WDF皆可實作64位元驅動程式）。

--此段資料來源為維積百科



* **Related parts of our lab**


我們先在Linux PC上測試scull device驅動程式，了解驅動程式之運作模式，並透過驅動程式對裝置進行讀寫。之後會繼續在板子上重複測試。



* **Questions about the topic or our lab**

無




###GPIO and I2C
* **Introduction**  

GPIO，通用型之輸入輸出（General Purpose I/O）的簡稱，功能類似8051的P0—P3，其接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出（GPIO），如當clk generator, chip select等。
既然一個引腳可以用於輸入、輸出或其他特殊功能，那麼一定有暫存器用來選擇這些功能。對於輸入，一定可以通過讀取某個暫存器來確定引腳電平的高低；對於輸出，一定可以通過寫入某個暫存器來讓這個引腳輸出高電平或者低電平；對於其他特殊功能，則有另外的暫存器來控制它們 。

I²C（Inter-Integrated Circuit）字面上的意思是積體電路之間，它其實是I²C Bus簡稱，所以中文應該叫積體電路匯流排，它是一種串列通訊匯流排，使用多主從架構，由飛利浦公司在1980年代為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。I²C的正確讀法為"I-squared-C" ，而"I-two-C"則是另一種錯誤但被廣泛使用的讀法。自2006年11月1日起，使用I²C協定已經不需要支付專利費，但製造商仍然需要付費以取得I²C從屬裝置位址。

--此段資料來源為維積百科

* **Related parts of our lab**  


我們可以用GPIO讓板子藉由感測器與外界溝通，若有DIY一些樹莓派或Arduino的經驗應該也會碰到這些東西(例如超音波距離感測器、蜂鳴器及LED等)都可以用板子上的GPIO控制。我們實驗中透過GPIO來控制Nitrogen6X上面的按鈕和LED。


* **Questions about the topic or our lab**

無