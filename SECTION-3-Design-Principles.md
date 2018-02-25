# Section 3. 設計原則
SOLID

一個好的軟體系統會從無瑕的程式碼開始。你可以說如果磚塊的品質不好，建築物的架構再好也沒用，但另一方面，用品質很好的磚塊也是能蓋出搖搖欲墜的建築物。這正是我們會需要SOLID原則的地方

SOLOD 原則告訴我們如何將函式與資料結構組成 class們，以及這些class們如何互相連結。這邊使用class這個字並不是表示這些原則只能夠套用在物件導向的軟體，Class在這邊只是很單純的代表一群函式與資料的集合。每個軟體系統都會有這樣的群組特性，無論這種特性叫class或者是其他的名字。

這些原則的目標是建立中間層的軟體架構能夠：
* 容忍改變
* 很容易被理解
* 可以成為基礎元件並被不同的軟體系統使用

中間層這個字眼是指這些原則是被程式設計師使用在模塊層級。這些原則被應用在程式碼的層級之上並且幫助定義被使用在這些模塊或元件中的軟體架構。

如同之前所說的用品質很好的磚塊也是能蓋出搖搖欲墜的建築物，所以也是有可能用這些完整規劃的模塊建構出一個一團亂的系統。正因為這個原因，在介紹完這些SOLID原則，便會馬上開始介紹Component的設計原則，再接著高層次的設計原則。

SOLID原則的歷史已經有一段時間了，我從八零年代晚期開始把他們組合在一起，同時間並與其他人在USENET上面辯論軟體設計原則。隨著時間過去，軟體原則也跟著有些變化，有一些被移除了，有幾個被合併在一起，也有一些被新增進來。最後的一組在21世紀初，雖然我用不同的順序介紹他們。

在大約2004年左右，Michael Feathers 寄了一個郵件給我如果我重新安排這些原則的順序，這些原則的第一個字母就會組成SOLID，這就是SOLID原則的誕生。

接下來的章節會更仔細的描述每一個原則，這邊看到的是這些原則的執行摘要：
* SRP: [單一功能原則](https://zh.wikipedia.org/wiki/%E5%8D%95%E4%B8%80%E5%8A%9F%E8%83%BD%E5%8E%9F%E5%88%99) (The Single Responsibility Principle )

做為一個康威法則的必然結果：一個軟體系統最好的架構是Barbara Liskov被使用該系統的組織的社交結構高度影響，所以每個軟體模塊只會有一而且是唯一個原因去改變它。
* OCP: [開閉原則](https://zh.wikipedia.org/wiki/%E5%BC%80%E9%97%AD%E5%8E%9F%E5%88%99) (The Open-Closed Principle)

Betrand Meyer 在1980年代使得這個原則出名。這要原則的精隨就是使得軟體系統容易被變更。軟體系統必須被設計成能夠允許系統行為可以由新加的程式碼改變而不是透過更改現有的程式碼。

* LSP: [里氏替換原則](https://zh.wikipedia.org/wiki/%E9%87%8C%E6%B0%8F%E6%9B%BF%E6%8D%A2%E5%8E%9F%E5%88%99) (The Liskov Substitution principle)

Barbara Liskov 於1988年對子型別最有名的定義。簡單來說，這個原則在說明從可替換的部分開始建立一個軟體系統，這些部分須遵守合約讓他們能夠被彼此互相替換。

* ISP： [接口隔離原則](https://zh.wikipedia.org/wiki/%E6%8E%A5%E5%8F%A3%E9%9A%94%E7%A6%BB%E5%8E%9F%E5%88%99) (The Interface Segregation Principle)

這個原則建議軟體設計師去避免對沒有使用的東西有所依賴，

* DIP: [依賴反轉原則](https://zh.wikipedia.org/wiki/%E4%BE%9D%E8%B5%96%E5%8F%8D%E8%BD%AC%E5%8E%9F%E5%88%99) (The Dependency Inversion Principle)
ㄒ
使用於實現高層次規範的程式碼不應該與實現低層次細節的程式碼有依賴性，反之亦然，細節不應該對規範有所依賴。

過去這幾年這些原則已經在不同的書裡鉅細靡遺地被介紹，接下來的章節會聚焦在這些原則與架構相關的影響而不是完整的討論。如果你原來並不熟悉這些原則那接下來的章節無法讓你充分了解這些原則的細節，建議你花些時間先研讀下面的文件。

例如，Agile Software Development,Principles, Patterns, and Practices, Robert C. Martin, Prentice Hall, 2002,
http://www.butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod
(or just google SOLID)
