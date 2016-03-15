#Lab5 Preview Report

###Topics
* **Accelerometers**
* **Web framework**

###Accelerometers
* **Introduction**<br/>
 　　加速計 (Accelerometer) 是測量相對於自由墜落狀態的物體加速度的儀器。舉例來說，如果將加速計放在桌子上呈靜止狀態（在你我所處的坐標系中），因為測量的參考是「自由落體狀態的加速計所處的坐標系」，所以量到的加速度應為地表附近重力加速度的值，方向為由地心朝向加速計。加速計量出的加速度為物理中的 Proper acceleration，「物體本身」所經驗到的加速度。常以 m/s<sup>2</sup> 計量，或是以地表重力加速度的量值當作一單位，例如 0.5 g，表示為 0.5 倍的重力加速度。其應用非常廣泛，用於偵測震動，如汽車、建築和地層活動等，也可測量斜度、兩點間距離的動態變化等。
* **Related part of the lab**<br/>
 　　本次實驗的 2.5 部分會第一次接觸它，體驗如何讀取不同介面的資料。
* **Questions about the topic or the lab**

###Web framework
* **Introduction**<br/>
 　　網站開發框架 (Web framework) 是由一組由多個軟體組成的網路開發環境。隨著時代的進步，用網路實現服務的要求日漸增加，網站的功能走向複雜多樣，以傳統方法架設網站曠日廢時，為了減輕開發者負擔，網頁開發框架於是誕生。優點在於開發者不必再寫以往過於瑣碎的程式碼，只需要精簡的幾句就能輕鬆實現功能，而且比起之前容易維護，除了物件導向語法和任意的URL指定之外，也附帶了許多開發會用到的函式庫，不必再自己寫。<br/>
 　　常見 Web framework 大都採取 MVC (Model-View-Controller) 架構，Controller 負責和 Model 調資料、處理使用者的讀取要求以及和 Model 互動之後將網頁資料傳給 View；Model 包裝了資料和商業邏輯，比如資料庫的操作；View則表示使用者介面。
* **Related part of the lab**<br/>
 　　本次實驗後面階段會用網頁顯示三軸加速計所捕捉到的資料。而在做 Mid-term project 的時候若以網頁開發框架來建立顯示介面的話會比直接撰寫 HTML 語法來得方便許多。
* **Questions about the topic or the lab**