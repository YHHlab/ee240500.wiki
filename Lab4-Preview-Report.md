# Lab4 Preview Report 

### Topics  
* Network file systems (do not limited to NFS only)

### Network file systems  
* **Introduction**  
首先，相對於本機端的檔案系統而言，分散式檔案系統（Distributed file system, DFS），或是網路檔案系統（Network File System），是一種允許檔案透過網路在多台主機上分享的檔案系統，可讓多機器上的多使用者分享檔案和儲存空間，對於嵌入式系統的開發，有很大的幫助  
Network file systems(NFS)最早之前是由"Sun"這家公司所開發，其特色是透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)，如同是一個檔案伺服器(file server)，對於客戶端，並非直接存取底層的資料儲存區塊，而是透過網路，以特定的通訊協定和伺服器溝通。藉由通訊協定的設計，可以讓客戶端和伺服器端都能根據存取控制清單或是授權，來限制對於檔案系統的存取。  
基本上，Unix-Like主機連接到另一部Unix-Like主機來分享彼此的檔案時，使用NFS確實快速且方便，而且其設定十分的簡單  
* **Related parts of our lab**  
NFS通常用在Unix作業系統上和其他Unix-like的作業系統，由於NFS的目的就是想讓不同的機器、不同的作業系統可以彼此分享個別的檔案，所以透過NFS伺服器，可以讓電腦把網路遠端的NFS伺服器分享的目錄，掛載到本地端的機器(嵌入式系統)當中，在本地端的機器看起來，那個遠端主機的目錄就好像是自己的一個磁碟分割槽。  
然而，在實作上有著必須克服的地方:  

1. 權限:因為在用戶端與伺服器端可能必須要具備相同的帳號才能夠存取某些目錄或檔案  
2. 遠端程序呼叫(RPC):必須被啟動(注意:RPC若重新啟動時，原本註冊的資料會不見，因此RPC重新啟動後，它管理的所有服務都需要重新啟動來重新向 RPC 註冊)  

* **Questions about the topic or our lab**  
NFC和藍芽有什麼最大的差別呢?  
既然藍芽可以做到傳輸資料，那麼NFC可以與其結合嗎?  
當然，現在手機這麼方便，NFC與APP間是可以做結合的嗎?  
RPC在電腦的存取資料上，還有什麼應用?  
