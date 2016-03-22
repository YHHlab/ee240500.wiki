# Lab6 Preview Report 

### Topics  
* Root file system build tools (do not limited to Linux or Yocto)  

### Root file system build tools  
* **Introduction**  
檔案系統是Linux不可缺少的一部份,，不過在Embedded System上資源有限，不可能建立像PC那麼大的檔案系統，系統工具程式必須經過精簡化將檔案縮小這樣才可節省Embedded System資源。  
例如，Yocto計劃，一個自由軟體專案計劃，它提供必須的標準以及高質量的架構、工具和方法論，以便降低嵌入式Linux軟體工程項目的複雜度，提高其可移植性，其目標在於創造出可以提供嵌入式linux開發的軟體工具，以改善軟體發展流程。於是乎，最後與openEmbedded計劃結合。  
因為它提供跨平台工具、元數據以及流程以利於快速和可複製的開發Linux嵌入式系統，所以可以透過這樣的開放源碼，去建立我們的Root file system。  


* **Related parts of our lab**  
在嵌入式系統中建立一個Linux系統，必須依賴一些軟體和工具。我們可以從開放源碼中得到Kernel、Userspace和Patch等等，也會做自己的工作，例如特定大小的文件系統、內核配置，然後應用適當的工具來建構特定的應用系統，例如針對ARM架構做一套系統。  
現在，由於我們要建立一個新的root file system，可是對於我們而言，親力親為實在是過於困難，所以就需要仰賴網路上所提供的工具、源碼。  
因此，通過提供通用的建構系統（Build System）和具備協同能力的開發技術，可以免除許多在Porting、Duplicating、Recreating和Maintaining的時間，也可以從源碼中，迅速地建立我們需要的root file system。

* **Questions about the topic or our lab**  
假設我們的嵌入式系統十分的簡單，不是現在用的板子，功能很少，那麼可否自行建立root file system呢?  
那麼我們應該依循怎麼的規則去建立?  