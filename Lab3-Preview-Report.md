# Lab3 Preview Report 

### Topics  
* Cross-compiler tool chains  
* CMake  

### Cross-compiler tool chains  
* **Introduction**  
Cross compiler顧名思義就是在某個系統平台(EX:Windows)下，利用Cross compiler所組成的編譯器，用某種程式語言寫成的原始碼（原始語言），可以產生在另一個系統平台(EX:Linux)中，轉換成另一種程式語言（目標語言），也就是執行檔的編譯器。  
當然所要建造的cross compiler環境是屬於後者，編譯完的程式是給其它硬體架構(EX:嵌入式系統)的機器執行。Cross compiler在目標系統平台不容易編譯時(EX:嵌入式系統)非常有用。  

* **Related parts of our lab**  
由於嵌入式系統通常沒有軟體開發環境，因此，為這類系統開發軟體時，通常需要使用Cross compiler(交叉編譯器)。  
而且，由於Compiler是很大的程式，需要快速運算以及較多的資源，如果由比較慢的系統平台來編譯，倒不如讓快速的平台來擔任編譯，會較有效率。  

* **Questions about the topic or our lab**  
所謂雞生蛋還是蛋生雞的問題，compiler本身可以寫成程式碼供人使用，那麼寫出compiler的程式碼又是什麼呢?  
又是怎麼提供這樣的介面讓人使用的呢?如何確保供人使用的compiler的完整性?  
另外，在硬體上又要怎麼去支援這些compiler的呢? 在相容性上會有那些問題產生? 例如，造成執行程式上會出現的bug以及資料損毀。

### CMake  
* **Introduction**  
CMake 為「cross platform make」的縮寫，是開放原始碼的跨平台的自動化建置系統，在CMake的指令下，可以讓我們更容易把程式建構於不同的平台，重要的是，它可以讓我選擇要產生的檔案。

* **Related parts of our lab**  


* **Questions about the topic or our lab**  