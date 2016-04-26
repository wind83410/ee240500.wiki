#Lab8 Preview Report
###Topics
*    GPIO
*    Linux device driver
*    I2S

<h3>GPIO</h3>
　　GPIO 全名為 General-purpose input/output，指在積體電路裡，運行中可由使用者控制的接腳 (pin)，顧名思義 GPIO pin 沒有特定的設計目的，其使用端看使用者如何操作。常見於多功能晶片、接腳較少的設備，以及嵌入式應用（如 Arduino 和 Rasberry Pi）。<br/>
**Related part of the lab**<br/>
　　本次實驗會用到 Nitrogen6x 上的 GPIO

<h3>Linux device driver</h3>

　　在 Linux 系統的設計裡，device driver 本身只提供「可以在硬體上做的功能」，但不包括「怎麼使用這些功能」，確立了其本身只作為應用和 device 之間軟體介面，不干涉在應用上如何操作該介面。比如，Linux 圖像顯示分成兩個部分： X server，僅負責偵測硬體存在並提供統一介面給其他使用它的軟體；視窗管理，僅操作前述的統一介面並提供使用者圖像介面以利操作，其運作不會直接接觸到硬體。另外，因為 device driver 作為硬體和應用程式的軟體介面，透過編寫不同的 driver 我們可以在硬體上做截然不同的事。<br/>
**Related part of the lab**<br/>
　　在本次實驗中探索的 Scull 就是 linux 裡 Character device 的一種。

<h3>I2S</h3>

　　I2S (Inter-integrated circuit) 為內部整合電路的略稱，為一種串列通訊匯流排。以 Multi-master multi-slave 的架構和兩道資訊串 SDA 及 SCL 讓電路與電路之間彼此溝通。溝通必須要透過一定的數據格式，比如 7-bit 或 10-bit 的通訊協定。當其中一個 Master 想要操作某個 Slave 時，必須先發出起始訊號 (SDA: negative-edged, SCL: High)，然後再傳出 Slave 在通訊協定中所分配到的唯一位址以及想做的事（讀或寫），待 Slave 端傳出位址接收成功的訊號之後，Master 便開始資料傳輸，傳輸結束之後Master會再發出結束訊號 (SDA: positive-edged, SCL: High)。而當多個 Master 同時想操作同一個 Slave 時，I2C 也有應對機制維持一個 Master 控制一個 Slave 的狀態。<br/>

