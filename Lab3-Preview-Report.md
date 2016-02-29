# Lab3 Preview Report
### Topics
* Cross-compiler toolchain
* CMake

### Cross-compiler toolchain

* **Introduction** <br/>
　　Cross-compiler toolchain 是一種在嵌入式系統中常見的跨平台開發模式。開發端(Build machine) 和編譯端 (Host machine) 皆在工作站進行，通常是 x86 架構，但是執行其所產生的機器碼的執行端 (Target machine) 是某一特定的嵌入式系統，如 ARM。其元素含有核心標頭檔 (kernel header)、GCC 編譯器、C/C++ 函式庫、負責生成和管理機器碼的Binutils。C/C++ 函式庫能讓開發變得容易，得以使用熟悉的 C/C++ 語法，而非使用難記又不人性的機器語言。考量到編譯出的機器碼所佔的容量，以及編譯器的選擇，在建立開發工具的過程中必須慎重選擇。

* **Related part of the lab** <br/>
　　在實驗中有個部份，用 tftp 下載以 ARM GCC 編譯過後的機器碼到板子上，並在板子上執行。因為在 Ubuntu 上我們直接套用寫好的開發工具，並編譯 C code，由板子執行，可以說我們使用了該跨平台開發模式。

* **Questions about the topic or the lab** <br/>
　　搞不太懂 ABI 和核心標頭，在函式庫與核心、使用者寫的程式碼與核心之間的溝通中，所扮演的角色。


### CMake
* **Introduction** <br/>
　　CMake 是可擴充、開放程式碼的跨平台系統，利用其特有的組態檔 CMakeLists.txt，並根據不同的使用環境如 Windows、Linux 等，轉換成可適應使用環境的組態檔，因此其運行不會因為編譯器不同而受到限制。此外，它也能建立靜態與動態函式庫，支援 in-place（程式碼和機器碼在同一個地方）和 out-of-place（程式碼和機器碼在不同處）建構等功能。

* **Related part of the lab** <br/>
　　在實驗中有個部分會修改 Root file system，有個地方會用到 cmake 指令，以及副檔名含有 cmake 字樣的檔案。

* **Questions about the topic or the lab** <br/>
　　因為第一次接觸，尚不完全理解 CMake 的強大之處，希望能看一些令人驚豔的例子。