# Lab6 Preview Report
###Topics

* Root file system build tools


### Root file system build tools
* **Introduction**

在Embedded System上資源有限，系統工具程式必須經過精簡化將檔案縮小這樣才可節省Embedded System資源。若我們沒有build system的話，每個應用程序都要自己定義，rootfs要重頭開始創建，且dependency等等都要自己手動去配置...等非常麻煩，所以若我們使用一些building tools的話，那dependency都會配置好，且會按照正確的順序下載，配置，編譯和安裝所有組件...等等一堆好處。Yocto Project是由Linux基金會發起的。核心項目有:BitBake, OpenEmbedded-Core, Poky。BitBake是一個building engine，它讀取配置文件並計畫一堆任務, 下載, 配置等等。OpenEmbedded-Core提供了所有building所必需的recipes、clasees和相關功能。Poky是Yocto Project的一個参考構建系統。它包含BitBake、OpenEmbedded-Core、BSP以及整合到構建過程中的其他任何程序包或layers。


* **Related parts of our lab**

這次會使用Yocto來build我們的rootfs。而當中會遇到的bitbake是一種軟體組建自動化的工具程式，像所有的build工具一樣(像是make)控制如何去構建系统並且解决構建依賴。但bitbake不是基于把依賴寫死了的makefile，而是收集和管理大量之間沒有依賴關係的描述文件，然後自動按照正確的順序來進行構建。有了bitbake後，OE(OpenEmbedded)便可以解決交叉編譯以及解決package之間的依賴關係。


* **Questions about the topic or our lab**

無