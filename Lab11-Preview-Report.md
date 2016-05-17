# Lab11 Preview Report

### Topics
*    AT commands
*    Short range and low-power wireless protocols

### AT commands
　　AT 指令集（AT commands），為控制數據機執行動作的一連串指令，如撥號、結束通話以及修改通訊相關參數（例如 Baud rate等）。因早期通行於 Hayes SmartModem 300 的數據機中，故又稱海斯指令集（Hayes commands）。使用該指令，可以控制數據機的兩個模式：一為資料模式（data mode），數據機把所有從電腦收到的訊號視為資料，並透過電話線傳給遠端數據機；二為指令模式（command mode），將收到的訊號編譯成指令傳給遠端數據機去執行。輸入連續三個加號「+++」並等待約一秒的暫停之後，方可由 data mode 轉換到 command mode；而反過來的話則須輸入「O」。

*    Related part of the lab <br/>
　　在本次實驗中要用到此指令集來設定 Zigbee。

*    Questions about the lab <br/>
　　在查資料的時候常看到很多非數據機的現代小型通訊設備都可以支援 AT command，但它當初是用來控制數據機的，為什麼這個舊時代下的產物會流傳至今呢？

### Short range and low-power wireless protocols
　　短距低耗能通訊協定，顧名思義專為短距離通訊所設計，距離尺度約莫 10 至 100 公尺之間，更短的有 10 公尺以下，應用在室內空間通訊、無線滑鼠和鍵盤、藍牙、WiFi等處。頻率從約 125 kHz 到 大概 10 GHz 都有，常見的頻帶為 2.4 GHz。

*    ZigBee <br/>
　　Zigbee 是以 IEEE 802.15.4 為標準發展而來的短距低功耗通訊協定，無阻礙可傳輸距離因低功耗的關係，僅有 10 到 100 公尺之間，頻帶則在 2.4 GHz。比起其他 WPAN 技術，Zigbee 相對較簡單和便宜，而這是它原先被開發的目的之一。其主要應用於無線電燈開關、IHD （In-home display）等或其他短程、傳輸速率要求低的應用。

*    Related part of the lab <br/>
　　本次所使用的無線傳輸裝置即為 Zigbee。