# Lab7 Preview Report
###Topics

* Source code debugger
* System emulator (e.g., QEMU)


### Source code debugger
* **Introduction**

典型的debugger通常能夠在程式執行時擁有以下這些功能，例如single-stepping，逐步執行程式碼，或是利用breakpoint使程式遇到各種種類的事件時停止，一般使用於使程式停止在想要檢查的狀態，以及追蹤某些變數(Varibles)的變化。有些debugger也有能力在想要除錯的程式在執行狀態時，去改變它的狀態，而不僅僅只是用來觀察而己。

除了軟體的debugger外，大部份現代微處理器它們都至少會擁有硬體的debugger(hardware-based debugging unit)，使得debug更加容易。在CPU設計裡，通常會有硬體支援single-steping程式，以及設置旗標（flag），除此之外還有指令組(Popek and Goldberg virtualization requirements)使之更加容易去設計debugger，讓debugger能夠在相同的CPU下執行時，有如使用純軟體debug一般。這樣CPU就可能在測試程式時，以全速執行的狀態下同時能夠保持程式執行速度，並使得其仍然保持在debugger的控制之下。

--此段資料來源為維積百科



* **Related parts of our lab**

這次實驗在PC端以helloworld.c來使用GDB，接下來會嘗試著在Nitrogen6X板子上使用GDB與GDBserver。




* **Questions about the topic or our lab**

無




###System emulator (e.g., QEMU)
* **Introduction**  

模擬器，其軟體稱為模擬軟體，是指主要透過軟體模擬硬體處理器的功能和指令系統的程式使電腦或者其他多媒體平台（掌上電腦，手機）能夠執行其他平台上的軟體。任何操作環境原則上可以模擬任何其他的操作環境。

--此段資料來源為維積百科

* **Related parts of our lab**  


這次實驗我們將使用QEMU模擬硬體並執行gdbserver，用PC執行gdb且連至gdbserver。


* **Questions about the topic or our lab**

無