# Lab2 Preview Report
###Topics

* Booting process of an embedded system board
* OS kernel and file system


### Introduction Booting process of an embedded system board
* **Introduction**

在嵌入式系統中，Bootloader是系統啟動後第一個執行的程式，目的是要將硬體初始化及讀進作業系統。Bootloader的角色就如同一般PC上的BIOS，但在嵌入式領域上我們不會稱之為BIOS。BIOS是存在主機板的flash ROM上，不同主機板通常都會特別撰寫不同的BIOS，而Bootloader與硬體的結合就沒有如此緊密。Bootloader在電源開啟後會讀進kernel。


* **Related parts of our lab**

由於Bootloader和CPU與電路配置有關，不可能有適用所有板子的Bootloader，開發時必須根據板子的規格進行移植。嵌入式Linux系統常用到的Bootloader有Redboot、Blob及U-Boot等。而我們課程所需要的為U-Boot。
這次的實驗中，我們可以學習如何將U-Boot寫到板子上的flash memory。大致的流程是利用主機電腦將U-Boot先放在SD卡(須先gparted)，再將SD卡插在板子上。最後利用kermit這個軟體從主機下指令控制板子將U-Boot從SD卡寫到flash上。


* **Questions about the topic or our lab**

上述裝U-Boot的流程是否一定要用SD卡？能不能用一般的隨身碟就好？畢竟板子上本來就有USB插槽。
(我的猜測：是否硬體與隨身碟的溝通牽扯到複雜的通訊模式而一般的嵌入式板子無法支援呢？)


###Introduce OS kernel and file system
* **Introduction**  

OS-kernel：


我們說的Linux其實指的就是核心。而核心本身就是一個檔案，這個檔案控制主機的所有硬體並且提供系統所有的功能。開機其實本身就是利用開機管理程式(例如這次實驗的U-Boot)將核心載入記憶體，核心載入適當的驅動程式後系統才能正常運作。


file system：


檔案系統是電腦儲存與組織資料的方法。檔案系統使用檔案和樹狀目錄等概念幫助使用者(人)管理資料。電腦真正在工作的東西就是硬體，儲存資料也是。檔案系統讓我們使用資料時不必關心資料確切儲存在物理硬碟的哪裡，只要記住這個檔案歸在哪個目錄下還有檔案的名字即可。


* **Related parts of our lab**  

這次實驗要把kernel及rootfs灌到板子上。大致的流程是利用主機電腦將kernel及rootfs先放在SD卡(一樣須先gparted)，再將SD卡插在板子上。板子開機並按reset鍵後，如果看到login訊息就是成功啦！


* **Questions about the topic or our lab**

如果是一步一步照著實驗流程走應該是不會有問題。


比較好奇的是不知道多久以後才有能力針對不同硬體編寫kernel（大學好像沒有這方面的課程？）