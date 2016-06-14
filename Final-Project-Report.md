# Final Project Report

### Autonomous garbage truck

*    **Objective**

以車子模擬垃圾車的行進，感測器探測行進時會發生的狀況:

1. 規劃車子行走路線以及停靠地點
2. 馬達控制：控制車子移動、決定車子的移動路線  

*    **List of software or hardware components**
  
1.    Boe-Bot Robot(車子)  
2.    Nitrogen6x(板子，伺服器提供應用服務)  

* **Implement**  
第一部分：  
建立地圖[map](https://drive.google.com/file/d/0BxjOic4hNFdOdFh0alQzRktINFE/view?usp=sharing)  
運用[Dijkstra's algorithm](https://zh.wikipedia.org/wiki/%E6%88%B4%E5%85%8B%E6%96%AF%E7%89%B9%E6%8B%89%E7%AE%97%E6%B3%95)求出每個地點的最短距離。  
第二部分：  
運用貪婪演算法，先找每個地點的鄰近地點，其鄰近地點到目的地的最短距離最小者，即為最短路徑選擇。  
[地點移動範例](https://drive.google.com/open?id=0BxjOic4hNFdOakxheC1GQkdLT0E)  
第三部分:  
利用地點相對距離，與現在的車子面向，得知行走路徑轉向等等，用以控制servo。  


* **Code**   
[code](https://drive.google.com/file/d/0BxjOic4hNFdOdWZPbW1DZTFWQmc/view?usp=sharing)  