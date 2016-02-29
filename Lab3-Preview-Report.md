# Lab3 Preview Report
###Topics

* Cross-compiler tool chains
* CMake


### Introduction Cross-compiler tool chains
* **Introduction**

在嵌入式系統中，Bootloader是系統啟動後第一個執行的程式，目的是要將硬體初始化及讀進作業系統。Bootloader的角色就如同一般PC上的BIOS，但在嵌入式領域上我們不會稱之為BIOS。BIOS是存在主機板的flash ROM上，不同主機板通常都會特別撰寫不同的BIOS，而Bootloader與硬體的結合就沒有如此緊密。Bootloader在電源開啟後會讀進kernel。


* **Related parts of our lab**

由於Bootloader和CPU與電路配置有關，不可能有適用所有板子的Bootloader，開發時必須根據板子的規格進行移植。嵌入式Linux系統常用到的Bootloader有Redboot、Blob及U-Boot等。而我們課程所需要的為U-Boot。
這次的實驗中，我們可以學習如何將U-Boot寫到板子上的flash memory。大致的流程是利用主機電腦將U-Boot先放在SD卡(須先gparted)，再將SD卡插在板子上。最後利用kermit這個軟體從主機下指令控制板子將U-Boot從SD卡寫到flash上。


* **Questions about the topic or our lab**

上述裝U-Boot的流程是否一定要用SD卡？能不能用一般的隨身碟就好？畢竟板子上本來就有USB插槽。
(我的猜測：是否硬體與隨身碟的溝通牽扯到複雜的通訊模式而一般的嵌入式板子無法支援呢？)


###Introduce CMake
* **Introduction**  

要介紹cmake之前，我認為必須先花更多的篇幅解釋一下make與makefile。
假想我們有一天需要跟數人合作撰寫一個程式，程式規模可能是數千上萬行的code並且分散數十個甚至上百個檔案。
可以想像光要編譯一次所需要鍵入的指令將會有多可怕。還有，如果我們只是改變一兩個原始檔，重新編譯程式的每一個原始檔根本是浪費生命。


解決的方法是：編譯每個原始檔時一併產生目的檔(object code)。如果某份原始檔更動了，僅僅需要重新編譯那份原始檔而產生新的目的檔，最後再通通由linker連結起來，這將會省掉很多不必要的編譯時間。


新的問題：局部編譯的確省了一些時間，但現在我們必須更仔細地判斷我們要重新編譯哪些檔案。如果只是改變一個原始檔那也就算了，但如果我們改變了一些檔案，很容易就會忘記要重新編譯當中的哪些。大家應該不會希望程式開發的階段每次都這樣麻煩。找出哪些檔案需要重新編譯其實是相當機械化的行為，如果以手動方式進行的話恐怕很容易漏掉一些。以上的麻煩過程其實都可以藉由make這個工具而自動化。


make:make能替我們執行編譯命令，它會檢查原始檔以及由它們產生檔案的時間記錄，接著他們只會重新編譯那些需要重新編譯的檔案。事前我們必須告訴make一些原始檔的資訊，它需要知道哪些檔案(target)依賴哪些檔案(dependencies)的相關細節，最後還需要知道我們確切想要如何建置(build)那些程式碼(就是產生檔案所需要什麼指令)。而這些資訊都會被存放在makefile這個檔案裡面。爾後我們要重新編譯程式不必輸入一大堆檔案的名字與library路徑，也不必費心挑出需要重新編譯的檔案，僅僅需要輸入make加上一點點簡短的指令就能達成我們的目的。


註：有時候我們下載並安裝軟體原始碼，當中就會看到別人幫我們寫好的makefile，我們只需要用make指令就能輕鬆編譯出執行檔。


* **Related parts of our lab**  

這次實驗要把kernel及rootfs灌到板子上。大致的流程是利用主機電腦將kernel及rootfs先放在SD卡(一樣須先gparted)，再將SD卡插在板子上。板子開機並按reset鍵後，如果看到login訊息就是成功啦！


* **Questions about the topic or our lab**

如果是一步一步照著實驗流程走應該是不會有問題。


比較好奇的是不知道多久以後才有能力針對不同硬體編寫kernel（大學好像沒有這方面的課程？）