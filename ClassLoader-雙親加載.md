所謂雙親委派是指每次收到類加載請求時，先將請求委派給父類加載器完成（所有加載請求最終會委派到頂層的Bootstrap ClassLoader加載器中），如果父類加載器無法完成這個加載（該加載器的搜索範圍中沒有找到對應的類），子類嘗試自己加載， 如果都沒加載到，則會拋出 ClassNotFoundException 異常， 看到這裡其實就解釋了文章開頭提出的第一個問題，父加載器已經加載了JDK 中的 String.class 文件，所以我們不能定義同名的 String java 文件。

為什麼會有這樣的規矩設定？

> 因為這樣可以避免重複加載，當父親已經加載了該類的時候，就沒有必要 ClassLoader 再加載一次。考慮到安全因素，我們試想一下，如果不使用這種委託模式，那我們就可以隨時使用自定義的String來動態替代java核心api中定義的類型，這樣會存在非常大的安全隱患，而雙親委託的方式，就可以避免這種情況，因為String 已經在啟動時就被引導類加載器（Bootstrcp ClassLoader）加載，所以用戶自定義的ClassLoader永遠也無法加載一個自己寫的String，除非你改變 JDK 中 ClassLoader 搜索類的默認算法。


### 類加載器責任範圍

上面我們提到每個加載器都有對應的加載搜索範圍
1. Bootstrap ClassLoader:這個加載器不是一個Java類，而是由底層的c++實現，負責在虛擬機啟動時加載Jdk核心類庫（如：rt.jar、resources.jar、charsets.jar等）以及加載後兩個類加載器。這個ClassLoader完全是JVM自己控制的，需要加載哪個類，怎麼加載都是由JVM自己控制，別人也訪問不到這個類
2. Extension ClassLoader:是一個普通的Java類，繼承自ClassLoader類，負責加載{JAVA_HOME}/jre/lib/ext/目錄下的所有jar包。
3. App ClassLoader：是Extension ClassLoader的子對象，負責加載應用程式classpath目錄下的所有jar和class文件。

---

## JAVA熱部署實現
首先談一下何為熱部署（hotswap），熱部署是在不重啟 Java 虛擬機的前提下，能自動偵測到 class 文件的變化，更新運行時 class 的行為。Java 類是通過 Java 虛擬機加載的，某個類的 class 文件在被 classloader 加載後，會生成對應的 Class 對象，之後就可以創建該類的實例。默認的虛擬機行為只會在啟動時加載類，如果後期有一個類需要更新的話，單純替換編譯的 class 文件，Java 虛擬機是不會更新正在運行的 class。如果要實現熱部署，最根本的方式是修改虛擬機的原始碼，改變 classloader 的加載行為，使虛擬機能監聽 class 文件的更新，重新加載 class 文件，這樣的行為破壞性很大，為後續的 JVM 升級埋下了一個大坑。

另一種友好的方法是創建自己的 classloader 來加載需要監聽的 class，這樣就能控制類加載的時機，從而實現熱部署。

### 熱部署步驟：

1. 銷毀自定義classloader(被該加載器加載的class也會自動卸載)；
2. 更新class
3. 使用新的ClassLoader去加載class

JVM中的Class只有滿足以下三個條件，才能被GC回收，也就是該Class被卸載（unload）：

* 該類所有的實例都已經被GC，也就是JVM中不存在該Class的任何實例。
* 加載該類的ClassLoader已經被GC。
* 該類的java.lang.Class 對象沒有在任何地方被引用，如不能在任何地方通過反射訪問該類的方法



### 資料來源
* https://kknews.cc/tech/x6vb5k8.html