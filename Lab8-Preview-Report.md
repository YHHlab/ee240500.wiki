# Lab8 Preview Report 

### Topics  
* Linux device driver  
* GPIO and I2C  

### Linux device driver  
* **Introduction**  
在 Linux 中，所有的設備都是一個檔案，每個檔案都有自己特殊的編號和型態，我們可以在 /dev 中找到目前系統所有的 device ，這些 device 不一定是實際存在的硬體，也有可能是以虛擬的方式掛載上去的。  
一般來說，Linux device driver 可分成 3 種類型：  
character device driver:  
可以用於硬體寫入讀取。  
block device driver:  
可以緩衝存取硬體的。  
network device driver:  
網路溝通的介面管道。  
* **Related parts of our lab**  
Driver 作為程式和元件之間的橋樑，所以是嵌入式系統的一個重點，它必須提供一些基本的使用介面，如讀、寫或是其他控制元件的指令，這主要由兩部份構成：初始化、結束元件以及使用元件。Driver 在初始化以及結束使用元件時必須向系統註冊或釋放元件；而在使用元件方面，Linux提供一個統一的 structure 來描述對元件的控制指令，而Linux device driver設計即是在學習如何使用 Linux 提供的介面來設計驅動程式。　　

* **Questions about the topic or our lab**  
對於傳感器，Driver的重要性有那些呢?  

### GPIO and I2C  
* **Introduction**  
GPIO，通用型之輸入輸出（General Purpose I/O）的簡稱，其接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為輸入、輸出或輸入與輸出，如當clk generator。也有暫存器用來選擇這些功能。對於輸入，一定可以通過讀取某個暫存器來確定引腳電平的高低；對於輸出，一定可以通過寫入某個暫存器來讓這個引腳輸出高電平或者低電平；對於其他特殊功能，則有另外的暫存器來控制它們。  
I²C（Inter-Integrated Circuit）字面上的意思是積體電路之間，它其實是I²C Bus簡稱，所以中文應該為積體電路匯流排，它是一種串列通訊匯流排，使用內送流量備援容錯機制從架構，使主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。  

* **Related parts of our lab**  
在嵌入式系統中，傳感器與元件都有許多的接腳可以使用，所以這類的PIN腳十分重要，例如，在Linux中，I²C已經列入了核心模組的支援了，更進一步的說明可以參考核心相關的檔案及位於/usr/include/linux/i2c.h 的這個標頭檔。OpenBSD則在最近的更新中加入了I²C的架構（framework）以支援一些常見的主控端控制器及傳感器。

* **Questions about the topic or our lab**  
這些PIN腳在物理上有沒有一些設計上的原則呢?  