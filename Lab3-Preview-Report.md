# Lab3 Preview Report 
### Topics
* Cross-compiler tool chains

* CMake

### Cross-compiler tool chains
* **Introduction**  

    Cross-compiler tool chains， tool chain （工具鏈）是執行軟體開發的一系列軟體開發工具。由於開發軟體需要一連串的工作，根據各項不同工作內容與目的，需要不一樣的工具。而各個工具完成自己的任務之後，需要將這寫待完成品街遇個下一個工具完成下一項任務，是為工具鏈。而cross-compiler（交叉編譯器）則是指一個在某個系統平台（computing platform）下可以產生另一個系統平台的執行檔的編譯器。由於不同的環境下（系統平台？）之下的執行檔是不同的，我們需要一個跨平台的翻譯工具，也就是cross-compiler。

* **Related parts of our lab**  
    這次實驗的目的就是實際安裝一個 Cross-compiler（這次使用ARM GCC）在Ubuntu Linux的作業系統下，使用ARM架構可以在不同環境下編譯各種程式，包含 kernel（內核）, application （應用程式）還有 libraries（函式庫）等等。tool chains

* **Questions about the topic or our lab**
建立$PRJROOT目錄的目的？

我不太懂這次Cross-compiler是cross 哪兩個東西之間的compiler？Ubuntun和誰嗎？還是系統平台是另外一種意義呢？

cross-compiler 還有 tool chains 是連在一起還是分開的兩個詞？

hard float的version意義與作用看的不是很懂？

g++的作用？

OpenCV的作用？

make uImage還有module的意義？

### CMake
* **Introduction** 
CMake 是「Cross Platform Make」的縮寫，是開放原始碼的跨平台的自動化建置系統。CMake 並不直接建構出最終的軟體，而是依照平台、編譯器產生標準的建構檔（如 Unix Makefile 或 Microsoft Visual Studio 的 projects/workspaces），然後再依一般的建置方式使用。我的理解是CMake先依照所處的平台（？）以及不同的編譯器，產生標準的建構檔（？），再去進行其他動作。它的特色是可以依照所處的平台使用其原本應有的方式建構，而不隨建構內容而動。

* **Related parts of our lab**  
在步驟1-4，我們這次使用cmake去設定我們的cross compiler去compile "OpenCV"(我不是很清楚OpenCV....）。

* **Questions about the topic or our lab**

1-4步驟的"p" option是什麼意思？

### other question
我看不太懂這次用到的應向黨的概念