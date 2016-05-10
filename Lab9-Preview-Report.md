#Lab9 Preview Report
###Topic
*    Programming microcontroller board

###Programming microcontroller board
　　Programming microcontroller board 是附有微控制器和控制機能所需的各式配備的控制用電路板，配備有微處理器、類比及數位 I/O、時脈產生器、記憶體以及其他所需的IC等等。用意在於可以直接拿來使用，讓需要的開發者不必再花時間布置硬體環境。不同於早期控制板必須要外接 EPROM 先儲存開發者的應用程式再插上並灌進控制板內，現在板子上的或甚至控制晶片裡的記憶體都大到可以儲存整個應用程式，可以直接透過 serial port 寫入；加上為控制板所設計的高階語言出現，讓開發者不必去直接接觸不人性化的機器語言。這兩個好處降低了控制板的使用門檻，讓非專業人士也能夠上手。
*    **Related part of this lab**<br/>
　　本次實驗會用上的是負責控制小車子的 Parallax 的控制板，並且將會學如何用 Propeller C 寫出控制用 Source code。