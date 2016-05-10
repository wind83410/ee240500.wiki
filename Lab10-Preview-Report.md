# Lab10 Preview Report

### Topics
*    Motor control with microcontroller
*    Compass sensors

### Motor control with microcontroller
　　馬達控制器是負責控制馬達運作在事先設定狀態的電子儀器，其功能包括手動或自動啟動和停止馬達、控制旋轉方向和速度以及力矩等。有別於用普遍用 MCU 做的馬達控制，用微控制器做的有其他的優點。例如用微控制器內建的類比比較器所做出的保護機制，相較於用 MCU 來的快上許多；例如微控制器中快速而解析度高的 A/D 轉換器，在監控和確認運轉狀態相當實用，而 D/A 轉換器則對於用電壓控制馬達的力矩和轉速的 variable-voltage drive 相當重要。

*    **related part of the lab** <br/>
　　本次實驗使用的是以負回授控制位置的 Servo controller，其有高加速度量值和控制精準等優點。

### Compass sensors
　　在電子錶、手機等電子儀器中的電子羅盤 (Compass sensors)，皆為固態羅盤，通常用兩到三個磁場感應器所製作而成，可輸出資料給微處理器使用。因為磁北極和地理北極位置不重合，故電子羅盤偵測出的方向需要用三角函數修正以得到地理上的正北。<br/>
　　最適合用來偵測地球磁場的內部結構是以 AMR 原理 (Anisotropic magnetic resistance) 實現的結構。藉由生成鎳鐵合金在矽晶體上，形成惠斯頓電橋，並以橋兩端的壓差來偵測單軸的磁場強度和方向，因為磁場的強弱會反映在電阻阻值的大小上。這種結構有高磁飽和抗性、高溫度抗性以及高精確度等優點。

*    **related part of the lab** <br/>
　　在實驗的最後會測試車子裡的電子羅盤。