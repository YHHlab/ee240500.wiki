# Midterm Project Report

### 警報&監視器
* **Objective**  
Nitrogen6X當作server收集sensor的資料，來判斷是否有天災發生(主要為地震)。  
而client端就可以連上server去看是否有狀況發生或者狀況評估。  
例如:在網頁上秀出x-y方向的位移加速度。  

* **List of software or hardware components**  

1. 3D accelerometer(三軸加速計)
2. Nitrogen6X  

* **Schematic or flow diagram of my system**  
accelerometer收訊號　→　Nitrogen6X　→　網頁(javascript or CSS)  
→ 判斷 → 發出結果

* **Implement**  
第一部分：  
利用canvas畫出三軸還有物體，之後利用三軸所取到的數據進行描繪程度的xyz分量向量，如此就有即時的物體受到震動時的三軸受力方向。  
[picture1](https://drive.google.com/file/d/0BxjOic4hNFdOWnBmcUJSeXdsU0k/view?usp=sharing)  
之後利用三軸的數據，一旦受力過大，會發出地震警訊。  
第二部分：  
模擬發生地震時的逃生(即走迷宮)，運用上下左右的二進位數據進行資料的判斷，建立二維的矩陣，之後以canvas呈現。 
[概念參考](http://oldj.net/article/javascript-maze/)   

* **Code**   
[CODE](https://drive.google.com/file/d/0BxjOic4hNFdObTl1QV96eW5iQ0U/view?usp=sharing)