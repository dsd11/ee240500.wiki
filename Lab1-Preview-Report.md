Topics

Booting process of an embedded system board
OS kernel and file system

Introduction Booting process of an embedded system board
在嵌入式系統中，Bootloader是系統啟動後第一個執行的程式，目的是要將硬體初始化及讀進作業系統。Bootloader的角色就如同一般PC上的BIOS，但在嵌入式領域上我們不會稱之為BIOS。BIOS是存在主機板的flash ROM上，不同主機板通常都會特別撰寫不同的BIOS，而Bootloader與硬體的結合就沒有如此緊密。Bootloader在電源開啟後會讀進kernel。

Related parts of our lab
由於Bootloader和CPU與電路配置有關，不可能有適用所有板子的Bootloader，開發時必須根據板子的規格進行移植。嵌入式Linux系統常用到的Bootloader有Redboot、Blob及U-Boot等。而我們課程所需要的為U-Boot。
這次的實驗中，我們可以學習如何將U-Boot寫到板子上的flash memory。大致的流程就是利用主機電腦將U-Boot先放在SD卡中，再將SD卡插在板子上。最後利用kermit這個軟體從主機下指令控制板子將U-Boot從SD卡寫到flash上。
Questions about the topic or our lab
上述裝U-Boot的流程是否一定要用SD卡？能不能用一般的隨身碟就好？畢竟板子上本來就有USB插槽。
(我的猜測：是否硬體與隨身碟的溝通牽扯到複雜的通訊模式而一般的嵌入式板子無法支援呢？)

Introduce OS kernel and file system

Introduction
OS-kernel：
我們說的Linux其實指的就是核心。而核心本身就是一個檔案，這個檔案控制主機的所有硬體並且提供系統所有的功能。開機其實本身就是利用開機管理程式(例如這次實驗的U-Boot)載入核心程式，且在核心載入適當的驅動程式後系統才能正常運作。
file system：
檔案系統是電腦儲存與組織資料的方法。檔案系統使用檔案和樹狀目錄等概念幫助使用者(人)管理資料。電腦真正在工作的東西就是硬體，儲存資料也是。檔案系統讓我們使用資料時不必關心資料確切儲存在物理硬碟的哪裡，只要記住這個檔案歸在哪個目錄下還有檔案的名字即可。
Related parts of our lab
Ubuntu的標準編譯器也是GCC，因此不論是在做自己的作業或者是project的時候都會不停地使用他來編譯程式。而這次的實驗會透過一個簡單的Helloworld範例來自己用GCC編譯一個Linux程式。

Questions about the topic or our lab
我對於使用GCC當預設compiler沒什麼問題，大家都這麼做的。