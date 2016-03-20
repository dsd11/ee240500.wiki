# Midterm Project Proposal


### Objective


期中：在網頁上做出地圖，用三軸加速器控制地圖裡的虛擬車子移動。

期末(循跡辨識)：讓車子不經人為控制，走在規劃的道路上。過程中能辨識前方的LED紅綠燈，紅燈停綠燈行。若遇到黃色STOP標示(地點隨機)則會明顯停下來5秒後再通過。若感測到前方路徑上有移動的物體會先停止待其通過在繼續前進。


### List of software or hardware components

* **Software**

HTML

JavaScript

OpenCV

* **Hardware**


自走車


鏡頭


超音波距離感測器


三軸加速器


蜂鳴器

### Schematic or flow diagram of your system

在Nitrogen6X上架一個camera，利用OpenCV辨識前方的紅綠燈等路標，甚至移動中的物體，除了影像辨識外會利用距離感測器輔助判斷。另外，偵測到黃色STOP標制，紅燈及移動中的障礙物時，蜂鳴器將發出警報。過程中所辨識出的資訊全部都會用網頁的方式顯示出來。