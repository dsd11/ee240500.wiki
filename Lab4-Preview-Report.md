# Lab4 Preview Report
###Topics

* Network file systems


### Introduction Network file systems
* **Introduction**

Network File Systems(NFS)最大的功能就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案。因此可以簡單的將他看做是一個檔案伺服器。NFS可以讓我們的PC來將網路遠端的NFS伺服器分享的目錄，掛載到本地端的機器當中。在本地端的機器看起來，那個遠端主機的目錄就好像是自己的一個磁碟分割槽一樣！

* **Related parts of our lab**

我們在host上建立NFS伺服器，將NFS directory作為我們板子的rootfs。我們不必再用SD卡替板子準備rootfs。在實驗的最後會透過NFS來將板子開機來測試是否成功。


* **Questions about the topic or our lab**

無