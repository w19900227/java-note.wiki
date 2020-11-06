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


### ClassLoader 做什麼的？
顧名思義，它是用來加載 Class 的。它負責將 Class 的字節碼形式轉換成內存形式的 Class 對象。字節碼可以來自於磁碟文件 *.class，也可以是 jar 包里的 *.class，也可以來自遠程伺服器提供的字節流，字節碼的本質就是一個字節數組 []byte，它有特定的複雜的內部格式。

> 有很多字節碼加密技術就是依靠定製 ClassLoader 來實現的。先使用工具對字節碼文件進行加密，運行時使用定製的 ClassLoader 先解密文件內容再加載這些解密後的字節碼。每個 Class 對象的內部都有一個 classLoader 欄位來標識自己是由哪個 ClassLoader 加載的。ClassLoader 就像一個容器，裡面裝了很多已經加載的 Class 對象。
---

### 延遲加載

JVM 運行並不是一次性加載所需要的全部類的，它是按需加載，也就是延遲加載。程序在運行的過程中會逐漸遇到很多不認識的新類，這時候就會調用 ClassLoader 來加載這些類。加載完成後就會將 Class 對象存在 ClassLoader 裡面，下次就不需要重新加載了。

比如你在調用某個類的靜態方法時，首先這個類肯定是需要被加載的，但是並不會觸及這個類的實例欄位，那麼實例欄位的類別 Class 就可以暫時不必去加載，但是它可能會加載靜態欄位相關的類別，因為靜態方法會訪問靜態欄位。而實例欄位的類別需要等到你實例化對象的時候才可能會加載。

---

### 各司其職
JVM 運行實例中會存在多個 ClassLoader，不同的 ClassLoader 會從不同的地方加載字節碼文件。它可以從不同的文件目錄加載，也可以從不同的 jar 文件中加載，也可以從網絡上不同的靜態文件伺服器來下載字節碼再加載。

> JVM 中內置了三個重要的 ClassLoader，分別是 BootstrapClassLoader、ExtensionClassLoader 和 AppClassLoader。

* BootstrapClassLoader 負責加載 JVM 運行時核心類，這些類位於 $JAVA_HOME/lib/rt.jar 文件中，我們常用內置庫 java.xxx.* 都在裡面，比如 java.util.、java.io.、java.nio.、java.lang. 等等。這個 ClassLoader 比較特殊，它是由 C 代碼實現的，我們將它稱之為「根加載器」。
* ExtensionClassLoader 負責加載 JVM 擴展類，比如 swing 系列、內置的 js 引擎、xml 解析器 等等，這些庫名通常以 javax 開頭，它們的 jar 包位於 $JAVA_HOME/lib/ext/*.jar 中，有很多 jar 包。
* AppClassLoader 才是直接面向我們用戶的加載器，它會加載 Classpath 環境變量里定義的路徑中的 jar 包和目錄。我們自己編寫的代碼以及使用的第三方 jar 包通常都是由它來加載的。

那些位於網絡上靜態文件伺服器提供的 jar 包和 class文件，jdk 內置了一個 URLClassLoader，用戶只需要傳遞規範的網絡路徑給構造器，就可以使用 URLClassLoader 來加載遠程類庫了。URLClassLoader 不但可以加載遠程類庫，還可以加載本地路徑的類庫，取決於構造器中不同的地址形式。ExtensionClassLoader 和 AppClassLoader 都是 URLClassLoader 的子類，它們都是從本地文件系統里加載類庫。

AppClassLoader 可以由 ClassLoader 類提供的靜態方法 getSystemClassLoader() 得到，它就是我們所說的「系統類加載器」，我們用戶平時編寫的類代碼通常都是由它加載的。當我們的 main 方法執行的時候，這第一個用戶類的加載器就是 AppClassLoader。

---

### 自定義加載器

ClassLoader 裡面有三個重要的方法 loadClass()、findClass() 和 defineClass()。

loadClass() 方法是加載目標類的入口，它首先會查找當前 ClassLoader 以及它的雙親裡面是否已經加載了目標類，如果沒有找到就會讓雙親嘗試加載，如果雙親都加載不了，就會調用 findClass() 讓自定義加載器自己來加載目標類。ClassLoader 的 findClass() 方法是需要子類來覆蓋的，不同的加載器將使用不同的邏輯來獲取目標類的字節碼。拿到這個字節碼之後再調用 defineClass() 方法將字節碼轉換成 Class 對象。

---

## 鑽石依賴


---
其次線程的 contextClassLoader 默認是從父線程那裡繼承過來的，所謂父線程就是創建了當前線程的線程。程序啟動時的 main 線程的 contextClassLoader 就是 AppClassLoader。這意味著如果沒有人工去設置，那麼所有的線程的 contextClassLoader 都是 AppClassLoader。

那這個 contextClassLoader 究竟是做什麼用的？我們要使用前面提到了類加載器分工與合作的原理來解釋它的用途。

它可以做到跨線程共享類，只要它們共享同一個 contextClassLoader。父子線程之間會自動傳遞 contextClassLoader，所以共享起來將是自動化的。

如果不同的線程使用不同的 contextClassLoader，那麼不同的線程使用的類就可以隔離開來。

如果我們對業務進行劃分，不同的業務使用不同的線程池，線程池內部共享同一個 contextClassLoader，線程池之間使用不同的 contextClassLoader，就可以很好的起到隔離保護的作用，避免類版本衝突。

如果我們不去定製 contextClassLoader，那麼所有的線程將會默認使用 AppClassLoader，所有的類都將會是共享的。

線程的 contextClassLoader 使用場合比較罕見，如果上面的邏輯晦澀難懂也不必過於計較。

JDK9 增加了模塊功能之後對類加載器的結構設計做了一定程度的修改，不過類加載器的原理還是類似的，作為類的容器，它起到類隔離的作用，同時還需要依靠雙親委派機制來建立不同的類加載器之間的合作關係。

### 資料來源
* https://kknews.cc/zh-tw/tech/34pn9ba.html