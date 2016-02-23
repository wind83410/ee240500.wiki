# Lab2 Preview Report

###Topic
* Bootloader
* File system

###Bootloader
* **Introduction** <br/>
　　Bootloader 是在開機流程中，負責載入系統核心的軟體。為說明其角色，以下簡單說明開機流程：電源開啟之後，系統會先執行存在ROM裡的基礎設定程式，設定硬體以做好開機的準備，如各個部份的初始化（CPU、控制單元等等）和記憶體對應，接著會載入 Bootloader，再透過其所輸入的核心資料開機。Bootloader 載入系統核心的方法有兩種，一是讀取外接硬體或是內部電路板上非揮發性儲存裝置中的核心資料，不需要使用者介入；二是可以藉由使用者輸入指令適當的設定，透過網路下載核心到系統。
* **Related part of lab** <br/>
　　本次的實驗要求在Ubuntu上架設tftp的伺服器，以及安裝核心資料在SD card上，便是為了讓我們以不同的方式開啟板子。前者為簡介中的第二種方法，透過網路從Ubuntu下載核心（但在系統電源關閉或是Reset之後就必須重新下載）；後者則是第一種方法。
* **Questions about the topic or the lab** <br/>
　　為什麼可以在核心尚未載入的狀態下，透過kermit去操作板子呢？

###File system
* **Introduction** <br/>
　　File system 是用來管理資料夾的資料和在儲存裝置或是網路上檔案的系統。File system 連結檔案的操作介面 (視窗) 和儲存裝置，讓在介面上的操作得以適當的變更儲存狀態，使用者不必找到精確的記憶體位置去做變更。其中跟開機最相關的是 Root file system，裡面包含操控硬體的硬體驅動程式，被Boot loader載入的核心接著載入 (mount) 它以控制硬體。其可以從各種儲存裝置的分割載入（硬碟、SD卡等），亦可透過 NFS protocol從網路載入。
* **Related part of lab** <br/>
　　本次實驗雖著重操作不同的開機模式，不過 File system 的概念也是理解開機過程中不可或缺的一環。而在實驗操作中，核心和 Root file system 是一起安裝到 SD 卡上的。
* **Questions about the topic or the lab** <br/>
　　相關資料中有提到在Unix系統裡，所有應用程式和使用者都能看到「檔案與資料的全域單一階層架構」(a single global hierarchy of files and directories)，不太理解那是什麼。