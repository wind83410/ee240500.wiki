#Lab7 Preview Report
<h3>Topics</h3>
*    [System emulator](#system-emulator)
*    [Source code debugger](#source-code-debugger)

<h3 id="SystemEmu">System Emulator</h3>
　　Emulator 是能讓一個計算機系統去模擬 ("emulate") 另外一種計算機系統的硬體或軟體，其中模擬者稱為 host，而被模擬者稱作 guest。只要是專為 guest 設計給的軟體在 Emulator 上都可以使用。比如小時候常用來玩 GAMEBOY 遊戲的 GBA Emulator，以及 Virtual Machine 等。

*    好處

    *    能夠去除資料和機器的配對專一性，讓非對應的機器也能夠開啟該類型的資料，比如只要有 ARM Emulator 就不需要特地弄到一塊 ARM 的板子來實驗 ARM Cross-compile chain。

    *    利用硬體設備優良的 host 模擬，可以達成既在 guest 環境下運作，又能不受制於安裝 guest 系統的嵌入式系統硬體，比如我們可以在 ARM Emulator 執行現有 ARM 板子跑不動或是跑太慢的 ARM 程式。

    *    省去移動資料到不同平台上的麻煩，直接在 host 端操作即可。

    *    可能有圖形介面讓使用者更容易操作。

*    壞處

    *    因為打破了資料與特定機器的配對專一性，常被用於盜版。比如只要有了 PS2 Emulator 之後，再將遊戲資料片的檔案從光碟中取出，就不必花任何一毛錢玩到價格昂貴的遊戲，但嚴重傷害了智慧財產權。

    *    Emulator 的執行環境必須要比該系統被實際使用的執行環境要來得好。 

**Related part of the lab**<br/>
　　本次實驗用 QENU 去模擬 ARM 平台，在其上架設 GDB Server 讓使用者可以透過 GDB 連線來除錯。
<h3>Source code Debugger</h3>
　　Source code Debugger 是專門找程式碼本身錯誤的程式。它可以在找出錯誤之後，將錯誤類型和錯誤位置顯示給程式開發者看；有的可以用於分析宣告的變數狀態、呼叫函數的次數、資料的流量控制等；此外，它能夠設立中止點 (breakpoint) 讓程式到進行到某個步驟即暫停，並逐行執行 (execute a line at a time)，開發者可以緩慢逼近錯誤發生的時機，並且有更多資訊可以找出錯誤的原因。如欲啟動，通常會加在編譯指令裡。

**Related part of the lab**<br/>
　　本次實驗會用到的是 GDB (GNU Debugger)，在 Linux 平台上的免費除錯程式。不同於之前所使用過的圖形介面 Debugger，它是以指令作為介面－－使用者想做什麼必須輸入相對應的指令。