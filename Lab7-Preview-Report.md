#Lab7 Preview Report
<h3>Topics</h3>
*    [Source code debugger](#source-code-debugger)
*    [System emulator](#system-emulator)

<h3 id="SystemEmu">System Emulator</h3>
　　Emulator 是能讓一個計算機系統去模擬 ("emulate") 另外一種計算機系統的硬體或軟體，其中模擬者稱為 host，而被模擬者稱作 guest。只要是專為 guest 設計給的軟體在 Emulator 上都可以使用。比如小時候常用來玩 GAMEBOY 遊戲的 GBA Emulator、在 Windows 裡裝有 Ubuntu 的 Virtual Machine 等。

*    好處

    *    能夠去除資料和機器的配對專一性，讓非對應的機器也能夠開啟該類型的資料，比如只要有 ARM Emulator 就不需要特地弄到一塊 ARM 的板子來實驗 ARM Cross-compile chain。

    *    利用硬體設備優良的 host 模擬，可以達成既在 guest 環境下運作，又能不受制於安裝 guest 系統的嵌入式系統硬體，比如我們可以在 ARM Emulator 執行現有 ARM 板子跑不動或是跑太慢的 ARM 程式。

    *    省去移動資料到不同平台上的麻煩，直接在 host 端操作即可。

    *    可能有圖形介面讓使用者更容易操作。

*    壞處

    *    因為打破了資料與特定機器的配對專一性，常被用於盜版。比如只要有了 PS2 Emulator 之後，再將遊戲資料片的檔案從光碟中取出，就不必花任何一毛錢玩到價格昂貴的遊戲，但嚴重傷害了智慧財產權。

    *    Emulator 的執行環境必須要比該系統被實際使用的執行環境要來得好。 

<h3 id="SourceCodeDebug">Source code Debugger</h3>