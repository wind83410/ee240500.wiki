# Lab2 Preview Report

###Topic
* Bootloader

###Bootloader
* **Introduction** <br/>
Bootloader 是在開機流程中，負責載入系統核心的軟體。為說明其角色，以下簡單說明開機流程：電源開啟之後，系統會先執行存在ROM裡的基礎設定程式，設定硬體以做好開機的準備，如各個部份的初始化（CPU、控制單元等等）和記憶體對應，接著會載入 Bootloader，再透過其所輸入的核心資料開機。Bootloader 載入系統核心的方法有兩種，一是讀取外接硬體或是內部電路板上非揮發性儲存裝置中的核心資料，不需要使用者介入；二是可以藉由使用者輸入指令適當的設定，透過網路下載核心到系統。
* **Related part of lab** <br/>
本次的實驗要求在Ubuntu上架設tftp的伺服器，以及安裝核心資料在SD card上，便是為了讓我們以不同的方式開啟板子。前者為簡介中的第二種方法，透過網路從Ubuntu下載核心（但在系統電源關閉或是Reset之後就必須重新下載）；後者則是第一種方法。
* **Questions about the topic or our lab**
