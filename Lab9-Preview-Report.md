# Lab9 Preview Report 

### Topics  
* Programming microcontroller board  

### Programming microcontroller board  
* **Introduction**  
微控制器(microcontroller)是將中央處理器、記憶體、定時器、計數器、輸入輸出介面等都整合在一塊晶片上的微型電腦，它的最大優點是體積小，但儲存量小，輸入輸出介面簡單，功能較少。  
microcontroller的軟體開發中，以往多使用組合語言，如今越來越多的使用C語言，部分整合式開發環境支援C++。microcontroller的軟體測試需要使用microcontroller開發器或模擬器。
目前許多microcontroller內建了ISP（線上編程設計）或支援IAP，使得開發microcontroller時不會損壞晶片的引腳，簡化了生產流程，大大提高了工作效率。

* **Related parts of our lab**  
嵌入式系統所必需的四個基本部分：一個中央處理器核心，程式記憶體(唯讀記憶體或者快閃記憶體)、資料記憶體(隨機存取記憶體)、一個或者更多的定時/計數器，還有用來與外圍裝置以及擴充功能資源進行通信的輸入/輸出埠，所有這些都被整合在單個microcontroller晶片上。  
由於，microcontroller具有豐富的輸入輸出裝置，例如模擬數字轉換器、定時器、串列埠，以及其他通訊介面，比如I2C。通常，這些整合在內部的裝置可以通過特殊的指令來操作。  
microcontroller價格低廉，卻能夠提供充足的程式記憶體、豐富的介面，以方便嵌入式系統的開發。

* **Questions about the topic or our lab**  
microcontroller的晶片，在物理上的結構如何設計呢?  
像這樣的IC大概要怎麼配置?  