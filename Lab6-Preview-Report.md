#Lab6 Preview Report
###Topic
* **Root file system build tools**

###Root file system build tools
* **Introduction**
    * Yocto <br/>
　　Yocto 是由 Linux 基金會所發起的大型計劃，旨在提供不受限於嵌入式軟體架構、讓開發者能簡便的自訂想要的 Linux 的開源開發工具。透過與其合作的硬體廠商所形成的物聯網 (IoT)，Yocto 能夠用其先進的層狀架構，支援物聯網內的各式平台，並以 BitBake 管理開發各個步驟（BitBake 能夠安排核心、檔案系統，以及所需要的軟體）。此外，層狀結構也讓程式碼容易重複使用。
    * BusyBox <br/>
　　BusyBox 是專門為記憶體有限的小型嵌入式 Linux 系統設計的開發工具箱，採用 uClib-C 和 glib-C 的函式庫，可見小容量是其所主打的優勢。BusyBox 包含的工具雖然比其他 GNU 系列來得少，但具備了開發所需的必備功能，可謂麻雀雖小五臟俱全。BusyBox 的特色之一是「可拆解」－－編譯程式碼時，可以用指令同時去除不需要的功能，而這考量到了機器本身資源有限，以及占用容量。
* **Related part of the lab**　<br/>
　　本次的 lab 就是透過 Yocto 製作根檔案系統。
* **Questions about the lab and the topic**　<br/>
　　目前沒有。 