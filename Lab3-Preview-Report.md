# Lab3 Preview Report
###Topics

* Cross-compiler tool chains
* CMake


### Introduction Cross-compiler tool chains
* **Introduction**


修過計算機結構的都知道，不同的CPU執行不同的機器碼（Instruction Set不同），而編譯器會根據它所在的機器產生對應的機器碼。如果我們想編譯一個可以在ARM實驗板子執行的程式該怎麼辦？直接在板子上編譯效率可能會不太好，因為處理器效能與記憶體容量都不及一般x86架構的個人電腦。如果直接在個人電腦上編譯，產生的程式將無法在ARM板子運作。這時就需要cross-compiler這個工具，它可以在A架構的電腦上編譯出B架構電腦可以執行的程式。


註：  以上比較強調CPU架構的不同，如果要跨作業系統也會需要cross-compiler。



* **Related parts of our lab**


這次實驗會用到gcc-arm-linux-gnueabihf及g++-arm-linux-gnueabihf在Host上編譯範例程式，再移植到板子上執行。



* **Questions about the topic or our lab**


編譯的指令只是將原本的gcc替換成arm-linux-gnueabihf-gcc，應該是不會有什麼問題。



###Introduce CMake
* **Introduction**  

要介紹cmake之前，我認為必須先花更多的篇幅解釋一下make與makefile。


假想我們有一天需要跟數人合作撰寫一個程式，程式規模可能是數千上萬行的code並且分散數十個甚至上百個檔案。
可以想像光要編譯一次所需要鍵入的指令將會有多可怕。還有，如果我們只是改變一兩個原始檔，重新編譯程式的每一個原始檔根本是浪費生命。


解決的方法：  編譯每個原始檔時一併產生目的檔(object code)。如果某份原始檔更動了，僅僅需要重新編譯那份原始檔而產生新的目的檔，最後再通通由linker連結起來，這將會省掉很多不必要的編譯時間。


新產生的問題：  局部編譯的確省了一些時間，但現在我們必須更仔細地判斷我們要重新編譯哪些檔案。如果只是改變一個原始檔那也就算了，但如果我們改變了一些檔案，很容易就會忘記要重新編譯當中的哪些。大家應該不會希望程式開發的階段每次都這樣麻煩。找出哪些檔案需要重新編譯其實是相當機械化的行為，如果以手動方式進行的話恐怕很容易漏掉一些。以上的麻煩過程其實都可以藉由make這個工具而自動化。


make能替我們執行編譯命令，它會檢查原始檔以及由它們產生檔案的時間記錄，接著他們只會重新編譯那些需要重新編譯的檔案。事前我們必須告訴make一些原始檔的資訊，它需要知道哪些檔案(target)依賴哪些檔案(dependencies)的相關細節，最後還需要知道我們確切想要如何建置(build)那些程式碼(就是產生檔案所需要什麼指令)。而這些資訊都會被存放在makefile這個檔案裡面。爾後我們要重新編譯程式不必輸入一大堆檔案的名字與library路徑，也不必費心挑出需要重新編譯的檔案，僅僅需要輸入make加上一點點簡短的指令就能達成我們的目的。


註：  有時候我們下載並安裝軟體原始碼，當中就會看到別人幫我們寫好的makefile，我們只需要用make指令就能輕鬆編譯出執行檔。


現在終於有make幫我們解決以上的問題了。可是，即便是打makefile，一行一行慢慢key也是挺麻煩跟耗時間的。還有，如果我整套原始檔想換到Windows上怎麼辦？或者換到Mac上怎麼辦？cmake這個工具就可以幫我們解決這些問題。我們只要在CMakeLists.txt這個檔案裡給定一些project的資訊，例如source在哪個資料夾，或者要build到哪個資料夾（一般會避開Source相關的資料夾，避免汙染）等等的資料，它就可以自動幫我們生成makefile。假設我想要跨平台呢？cmake在Windows上支援Visual Studio、Codeblocks等等，在Mac上支援Xcode。簡單來說，它讓我們的開發過程更加自動化甚至提供跨平台的功能。


* **Related parts of our lab**  


這次的實驗我們將下載openCV原始碼，裡面有已經寫好的CMakeLists.txt，我們只需要make就可以直接編譯。

小分享：  為了方便預習嵌入式實驗，我買了Intel第六代的CPU最入門款雙核Pentium-G4400(只要台幣2000元)，搭配DDR4的8G記憶體，128G-SSD灌Ubuntu作業系統。編譯kernel花了7分鐘整，編譯openCV花了9分40秒。

* **Questions about the topic or our lab**


cmake基本上沒有什麼特別的觀念，只要照著實驗流程就不會出問題。


我在自己的PC上處理過fruit.jpg，產生的結果是邊緣偵測（用Canny演算法）。
[點此看輸出圖片](http://i.imgur.com/tgqBeGE.jpg)