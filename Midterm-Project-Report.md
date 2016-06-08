# Midterm Project Proposal

### 警報&監視器
* **Objective**  
(Mid 主要目標)  
Nitrogen6X當作server收集sensor的資料，來判斷是否有天災發生(主要為地震)。  
而client端就可以連上server去看是否有狀況發生或者狀況評估。  
例如:在網頁上秀出x-y方向的位移加速度。  
(Final 主要目標)  
Boe-Bot Robot去動態偵測天災人禍(讓車子到處跑去偵測狀況)。  
假設有重大災害，則會響鈴。  
(optional or final)  
此外有webcam去做影像紀錄，如果發現有異物則發出訊息且拍照。

* **List of software or hardware components**  

1. (Mid 主要器材)3D accelerometer(三軸加速計)
2. (Final)Boe-Bot Robot(車子)
3. (optional or final)webcam(攝影機)  

* **Schematic or flow diagram of my system**  
(Mid)
accelerometer收訊號　→　Nitrogen6X　→　網頁(javascript or CSS)  
→ 判斷 → 發出結果
