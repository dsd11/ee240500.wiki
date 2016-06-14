以下內容我會著重在:1.功能描述 2.程式運作流程 3.遇到的問題與解決的方法 4.程式碼


省略精緻的排版、插圖等。

1.功能描述：


a.自走車搭載Webcam(連接在Nitrogen 6X或PC)隨機巡航，並利用超音波感測器避免與障礙物撞擊。


b.若所搭載的Webcam沒有偵測到人臉，則繼續巡航。


c.若偵測到畫面中出現人臉，蜂鳴器會逼逼兩聲後進入警戒模式。


d.需要在10秒內對攝影機比出特定手勢離開警戒模式(解鎖)，否則喇叭會放出警報。





2.程式運作流程：
我用到的程式有課程的XBee_test(修改成發送單個字元指令)，以及opencv手勢辨識外，還外加了臉部偵測。

一開始先啟動臉部偵測的Python code，我在Python code中加入了subprocess外部程式呼叫，一旦偵測到臉部，便會執行XBee_test程式發送一字元指令告訴車子進入警戒模式，隨後呼叫另一個外部程式手勢辨識。在手勢辨識程式啟動後若偵測到特定的手勢則會呼叫XBee_test發送一字元指令解鎖。


※subprocess examples:


subprocess.Popen(["/home/ell/project/XBee_test1", "/dev/ttyUSB0"])


subprocess.Popen(["python", "/home/ell/project/gesture-opencv/gesture.py"])



3.遇到的問題與解決的方法

a.Boe-Bot核心資源問題：我計算過我原本的程式運用到的核心數目如下：1 core for main function, 1 core for Ping, 2 cores for Servos(Ping的旋轉馬達與車子移動的前進後退馬達), 2 cores for XBee, 2 cores for music以上總共剛好用掉8個cores，但是程式一直無法正常啟動(音樂放不出來)。


解決方法：我把music()這個功能獨立出一個project燒到板子上確定能正常運作，證明程式碼本身沒有問題。其他functions我也都分別獨立出來燒錄一次確認能正常運作。後來我嘗試著將原本平行執行的functions逐漸整併到較少數量的core，當core數量低到某個程度之後整個程式就能正常運作了。後來我逐步去查看music()所用到的functions，發現所用到的core數目應該是大於網站上所說的2個。



b.臉部偵測問題：因為臉部偵測有一定的不準度，會隨機性的將環境物品誤認為人臉。若我直接根據原始程式的判斷發送警報訊號則車子一定會常常莫名其妙進入警戒模式。


解決方法：我嘗試著在原本的code裡面額外加入一些判斷，若程式判定是臉的即時頻率高過某個門檻後，才認為真的有人臉出現。



4.程式碼：


a.車子 Propeller-Boe-Bot-Receiver.c


b.臉部辨識 face_detect.zip


c.手勢辨識 gesture-opencv.zip