# Lab7 Preview Report 

### Topics  
* Source code debugger  
* System emulator (e.g., QEMU)  

### Source code debugger  
* **Introduction**  
除錯器(Debugger)，指一種用於偵錯其它程式的電腦程式及工具。能夠讓程式碼在指令組模擬器(ISS)中可以檢查運行狀況以及選擇性地運行，以便排錯、除錯(debug)。  
有鑑於我們常常需要在不同平台開發與進行測試，在Windows下有非常方便的GUI工具如Visual Studio可以幫我們進行除錯的工作, 但是在Linux Console下要追查某個bug或異常可能就不是這麼直觀，因此我們需要借用一些除錯器(例如gdb)來追蹤某個bug生成的原因。　　

* **Related parts of our lab**  
debug是開發任何嵌入式系統的重要組成部分。我們需要熟悉debugger能夠迅速找出錯誤的位置。寫任何程式，用人眼去除錯有其難度，所以利用debugger可以幫助我們初步找出程式的錯誤。同時，debugger也可以幫助開發人員來學習這些規範和守則，同時觀察其結果。  

* **Questions about the topic or our lab**  
dedugger和compiler的差別有哪些?  
那麼dedugger和compiler在寫程式上能夠相輔相成嗎?  

### System emulator (e.g., QEMU)  
* **Introduction**  
系統模擬器(System emulator)，提供一個可以執行完整作業系統的完整系統平台，具有模擬處理器和它的工作原理類似於一個實際的嵌入式主板（例如Nitrogen6X），除了真正的傳感器和硬件的投入之外，所以它是一個方便的工具幫助我們去模擬環境。  
例如QEMU，具有如高速度及跨平台的特性。經由kqemu或qemu-kvm這個加速器，QEMU甚至能模擬至接近真實電腦的速度。

* **Related parts of our lab**  
因為編寫程式上的需求，使用System emulator可以幫助我們模擬許多環境下的開發，省去了許多不相容的困擾，同時也可以在迅速切換在不同的環境下的開發模式，使得在開發嵌入式系統的過程中會變得更容易，在除錯、預先測試上有很大的幫助。  

* **Questions about the topic or our lab**  
除了QEMU之外，還有哪一些System emulator呢?  
那麼那些System emulator有哪些差別呢?  
在不同的作業系統下使用不同的System emulator會不會有任何影響?  