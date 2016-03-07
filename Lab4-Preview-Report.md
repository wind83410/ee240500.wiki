#Lab4 Preview Report

###Topic
* Network file system (NFS)
* IP and netmask

###Network File System
* **Introduction** <br/>
 　　Network file system 是在網路上建立的共享檔案系統。由伺服器端 (Server) 提供以及維護共享檔案系統中的內容，使用者們 (users) 能夠透過網路和伺服器連線，根據伺服器所開放的權限，讀取、寫入和執行該系統所儲存的檔案。優點在於能夠節省使用者的硬體空間，只要連上網路就能夠擁有想要的功能，不必擔心儲存空間和功能之間的取捨，而且可以在不佔記憶體空間的前提下擴充功能，只要把檔案放到該類型的檔案系統即可；缺點是需仰賴網路連線。NFS 會直接使用到核心功能，因此核心必須能夠支援，服務提供者才能夠架設。
* **Related part of the lab** <br/>
 　　NFS 為本實驗的重點，包括 server 的架設、核心的重新編譯，以及將 NFS 設為板子的 root file system 然後用網路開機。
* **Questions about the lab and the topic**

###IP address and Netmask
* **Introduction** <br/>
 　　IP 位址 (IP address) 指的是流通於區域網路或網際網路中的封包上面所記載的主機位址，與子網路遮罩 (Netmask) 共同定義出該主機所在的網域 (Net ID) 以及主機號碼 (Host ID)。目前流通最廣的 IPv4 定義以 32 bits 組成一個 IP 位址，並將 IP 位址分成兩類：公共 IP (Public IP) 和私有 IP (Private IP)，前者為連上網際網路的必備，後者則無法連上，常用於區域網路內。
表示法：192.168.1.2/24 (表示子網路遮罩前面的24位數字都是1，相當於255.255.255.0)
* **Related part of the lab** <br/>
 　　實驗中有關於 U-boot 指令對網路選項的設定。
* **Questions about the lab and the topic**