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
CMake 為「cross platform make」的縮寫，是開放原始碼的跨平台的自動化建置系統，其方式和Unix的Make相似，只是CMake的組態檔取名為CmakeLists.txt。  
在CMake的指令下，可以讓我們更容易把程式建構於不同的平台，重要的是，它可以讓我們選擇要產生的檔案，CMake也不直接建構出最終的軟體，而是產生標準的建構檔(EX:Makefile)，使得我們可以用標準的方式建構它的軟體。  

* **Related parts of our lab**  
由於CMake可以編譯原始碼、製做程式庫、還可以用任意的順序建構執行檔，這大大的幫助了我們在兩個跨平台的介面中建立良好的環境去編譯程式，尤其對嵌入式系統這種沒有軟體開發環境的情況而言，更加的幫助我們去實作。  

* **Questions about the topic or our lab**  
在兩個不同環境下建立一個良好的介面供人使用，要如何處理程式與程式之間相容的問題?  
另外，在資料存取的過程中，會不會因為介面的不同而有所遺失資料的情況發生?  
假設發生了程式或資料上的毀損，那我們應該由哪一端發起修復呢?  
狹隘一點，如果都是使用同一系列的板子，怎麼不要用一個以這個系列為基礎的環境下，去建立一個編譯環境呢?  
如此一來，不只是在商業上可以得到軟體的服務利益，也可以解決許多相容性的問題。  
