# Lab2 Preview Report 

### Topics  
* Introduce U-BOOT
* Introduce file system

### Introduce U-BOOT  
* **Introduction**  
嵌入式Linux系統幾乎無所不在。然而，在這些各式各樣不同的平台中安裝與啟動Linux卻是個艱難的工作。由於平台差異性造成開發上的困難，因此希望能夠擁有一個功能強大且支援大量平台的Boot Loader來簡化開發的過程。而U-Boot就是在這種期望下所產生出來的產物。
全名為"Universal Boot Loader"，U-Boot開發的方式非常接近Linux，甚至有部分的程式亦直接取自Linux原始程式，事實上，U-Boot不僅僅支持嵌入式Linux系統的引導，也支持其他嵌入式系統，這是U-Boot中Universal的一層含義。

* **Related parts of our lab**  
Boot Loader即是在系統電源打開後最早執行的一小段程式，然而，在嵌入式系統中的Boot Loader則較為複雜，因為大部分的平台中並沒有BIOS來處理系統初始化的動作，且微處理器、記憶體控制器與其它的特定的硬體，其初始化的方式亦隨著CPU或平台的不同而不同，因此不希望將初始化交給作業系統，而是由Boot Loader來執行。  
而這次的實驗會用到的板子為Nitrogen6X，將在這塊板子上學會U-boot的實作。

* **Questions about the topic or our lab**  
    Q: 選擇U-Boot作為這次實驗的理由有哪一些呢?  
    A:(根據網路資料所得結論)  
    1. 開放源碼  
    2. 支持多種嵌入式操作系統內核  
    3. 支持多個處理器系列  
    4. 較高的可靠性和穩定性  
    5. 高度靈活的功能設置  
    6. 豐富的設備驅動源碼  
    7. 強大的網絡技術支持  

    另外，一個運作於嵌入式系統中的Boot Loader希望提供下列功能:  
    1. 初始化硬體，特別是記憶體控制器  
    2. 提供啟動時的參數給作業系統  
    3. 啟動作業系統  

### Introduce file system  
* **Introduction**  
作業系統中的檔案系統(File System)可說是最基本的架構，因為程式之間相互溝通的方法，都是與檔案儲存的類型息息相關。而整個檔案系統可以簡單的分為二種類型:  

    1. 共用與非共用檔案  
    共用檔案是指允許其他主機存取的檔案，而非共用檔案則只供本機使用。  

    2. 變動與固定檔案  
    變動檔案是指不需透過系統管理員的更改，而可自動變更內容的檔案，例如資料庫檔案，而固定檔案則是指內容不會自動變更的檔案，例如一般的文件或是二進位檔。

* **Related parts of our lab**  
在本次實驗中，kernel以及rootfs的file system是一起安裝到SD卡上後，以利U-boot的執行。

* **Questions about the topic or our lab**  
在file system之下的存取機制是如何存取的呢?  
存入哪些區塊的依據為何?  
在重複讀寫之下，file system是要怎麼去維護呢?  