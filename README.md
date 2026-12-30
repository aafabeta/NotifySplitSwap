# NotifySplitSwap  
### 效果預覽  
<img width="2208" height="1840" alt="Screenshot_20261228-120209" src="https://github.com/user-attachments/assets/fc45e334-bcb8-4992-95d0-35fd0988dbf7" />  
<p align="center">左右互換的通知面板</p>

### 使用說明  
安裝模組之後，作用域勾選`SystemUI`，重啟SystemUI，模組即生效。通知欄中央會有一個小桿桿，快速點兩下即可對調方向，邏輯就跟你平常在用分割畫面一樣（雖然其實根本沒有人在用分割畫面這破功能）。  

### 特性
- 狀態獨立記憶：  
  鎖定畫面和解鎖後的通知欄是分開記憶的。<br>
  <br>  
- 直覺視覺回饋：  
  點一下小桿桿，也會有視覺回饋，暗示你多按幾下會有事情發生。我討厭不看說明書的人，但我做的東西必須不看說明書也會用。如果做到這樣了你還不會用，那就不是你我的問題了，而是Google的問題，因為這個邏輯是學Google原生系統的。  

### 測試環境
Google Pixel Fold   
Android 16, CP1A.260505.005  
KernelSU v3.3.1, LKM  
LSPosed API 102<br>
<br>
***適用於折疊裝置。***<br>
<br>

### 關於開發(Vibe Coding)  
有使用Gemini生成的程式碼，因此在包名加上`vb`，表示使用Vibe Coding完成。

### 垃圾話
<details>
<summary><b>（點此展開）</b></summary>
首先，我要稱讚Google的美術設計，說好不好看太籠統也太主觀，但它是和諧的，看起來非常適合長在這個手機上，也有可遵循的設計語言，比小米那個一臉假樣的液態玻璃要好多了。  
但Google最大的問題就是，缺乏人文關懷、缺乏歷史觀念、缺乏文化素養。<br>
​<br>  
「通知在左、快速設定在右」這個設計，早在Android 3.0和4.0就已經刻在每一個平板用戶的潛意識裡了。這個設計有多好用？到了iOS 11，iPhone變成全螢幕設計的時候，也被蘋果拿到iOS上面去用了。<br>
<br>
<img width="1200" height="750" alt="68a004792ea834ed40c5958a35571a0e-1200-80 jpg" src="https://github.com/user-attachments/assets/4d2606ae-6ef5-476c-87e6-749ed92af43e" /><br>
<p align="center">android 3.0的快速設定，<a href="https://www.techradar.com/reviews/pc-mac/tablets/android-3-0-honeycomb-937798/review/5">圖片來源</a></p><br>
<img width="701" height="438" alt="images (1)" src="https://github.com/user-attachments/assets/2a1f26bf-5cc5-4783-ad73-e150e7879d4b" /><br>
<p align="center">android 4.2的通知欄，<a href="https://arstechnica.com/gadgets/2012/11/review-android-4-2-is-a-sweeter-tasting-jelly-bean/">圖片來源</a></p><br>
<img width="1142" height="644" alt="iPhone_X_gestures_571x321 jpg large" src="https://github.com/user-attachments/assets/a743f5ba-f7ae-4e2d-a8c3-8a4440b78550" /><br>
<p align="center">iOS 11的控制中心，<a href="https://www.apple.com/kw/newsroom/2017/09/the-future-is-here-iphone-x/">圖片來源</a></p><br>
<br>
結果在Android 12L的時候，不知道哪一個喝醉的工程師說「嘿！我們來給他左右對調吧！」重點是，他的上級主管居然還同意了？<br>
<br>
好那你說你要左右對調就算了，結果你還對調一半，把通知圖示和時鐘留在左上角，通知面板卻移到右邊；快速設定的狀態氣泡留在右上角，快速設定面板卻移到左邊。<br>
<br>
每次查看通知或調整快速設定，都得花 0.1 秒移動視線，再花 0.1 秒確認東西為什麼不在眼前。每次浪費 0.2 秒，一天操作幾百次，長期累積下來只會讓人感到疲勞和煩躁。<br>
<br>
因此才要設計這個模組，把反人類的排版改正。  
</details>
