


* centos build curl
  1. download curl-7.61.1.tar.gz and build
  2. rm protocol_bak
  3.

* centos curl-7.48.0 build error:
   todo: make[2]: *** No rule to make target '../docs/curl.1', needed by 'src/tool_hugehelp.c'.  Stop.

  https://github.com/curl/curl/issues/1230

* "error while loading shared libraries"

  http://www.monster.com.tw/archives/923

  執行程式時, 若遇到

  ./update_item: error while loading shared libraries: libsqlrclientwrapper-0.40.so.1: cannot open shared object 
  file: No such file or directory

  像這樣的錯誤訊息 , 表示程式中所需的 so 檔(share library) 沒找到 , 要修改 /etc/ld.so.conf 加上這個目錄 , 
  改完要下 ldconfig –v 讓路徑生效

  可以用 ldd 看該程式所使用到的 shared library 有那些, 及 lib 路徑


* openssl

  https://github.com/openssl/openssl

  source install openssl in ubuntu:
  https://stackoverflow.com/questions/3016956/how-do-i-install-the-openssl-libraries-on-ubuntu

* nm

    T
　　该符号位于代码区text section。

    U
　　该符号在当前文件中是未定义的，即该符号的定义在别的文件中。例如，当前文件调用另一个文件中定义的函数，在这个被调用的函数在当前就是未定义的；但是在定义它的文件中类型是T。但是对于全局变量来说，在定义它的文件中，其符号类型为C，在使用它的文件中，其类型为U。

* libmosquitto

   https://github.com/eclipse/mosquitto

   compile step:
   1. mkdir build
   2. cd build
   3. cmake ..
   4. make -j8

*  OCCI

   Oracle C++ Call Interface

   C++ Call Interface Programmer's Guide
    https://docs.oracle.com/cd/B28359_01/appdev.111/b28390/toc.htm

    https://oradim.blogspot.com/2009/08/getting-started-with-occi-linux-version.html

    download ->

    https://www.oracle.com/technetwork/topics/linuxx86-64soft-092277.html

    Getting Started with OCCI (Linux Version)

    https://oradim.blogspot.com/2009/08/getting-started-with-occi-linux-version.html

* boost-install

  http://valleylord.github.io/post/201601-boost-install/


* ICU 

  is a mature, widely used set of C/C++ and Java libraries providing Unicode and Globalization support for software applications. ICU is widely portable and gives applications the same results on all platforms and between C/C++ and Java software.

  http://site.icu-project.org/home

* leak-canary

  https://www.liaohuqiu.net/cn/posts/leak-canary-read-me/

实现目标:				
* web image

  a. glide :  https://github.com/bumptech/glide

  b. AUIL : https://github.com/nostra13/Android-Universal-Image-Loader

			
* 存储介质json/xml
	
  a. LruCache : 
	https://developer.android.com/reference/android/util/LruCache

	https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/util/LruCache.java		

  b. DiskLruCache : 

	https://android.googlesource.com/platform/libcore/+/jb-mr2-release/luni/src/main/java/libcore/io/DiskLruCache.java

	https://github.com/JakeWharton/DiskLruCache

  c. dualcache	
	https://github.com/vincentbrison/dualcache

  d. Store

	https://github.com/NYTimes/Store

  e. RxCache

	https://github.com/VictorAlbertos/RxCache

* JNI编程 详尽 Java Native Interface Programming 

  http://journals.ecs.soton.ac.uk/java/tutorial/native1.1/implementing/index.html

* native app crash signal debug:

  https://source.android.com/devices/tech/debug/native-crash

* googlesamples

  https://github.com/googlesamples

* android memory leak detection : leakcanary
  
  https://github.com/square/leakcanary

* /dev/kvm is not found ubuntu

  https://askubuntu.com/questions/564910/kvm-is-not-installed-on-this-machine-dev-kvm-is-missing

* android-client-server-implementation

  http://androidsrc.net/android-client-server-using-sockets-client-implementation/

  http://androidsrc.net/android-client-server-using-sockets-server-implementation/

* Gradle中禁用javadoc : Disable all JavaDoc in Gradle

  https://stackoverflow.com/questions/34874175/disable-all-javadoc-in-gradle

* 深入Layoutmanager : deep dive into recyclerView layoutmanager

  https://www.slideshare.net/hagikuratakeshi/deep-diveintolayoutmanager?from_action=save

* recyclerview

  https://developer.android.com/topic/libraries/support-library/packages#v7-recyclerview

* CircleImageView

  https://github.com/hdodenhof/CircleImageView

* glide

  https://github.com/bumptech/glide

* git push origin HEAD:refs/for/master

* 部分exception不支持跨进程抛出 :
  E/JavaBinder( 8117): *** Uncaught remote exception!  (Exceptions are not yet supported across processes.)
  E/JavaBinder( 8117): java.lang.ArrayIndexOutOfBoundsException: length=10; index=20


* improve communication sill :
  1. care all kinds of area, you should not block by owned area, but also pay attention to other area,
    such as rd, market, sale, business analyst etc.
  2. other department or people push you, and self-start, do contribution to you company.
  3. communication should not start at or depend on meeting, face to face talk/mail are also good ways.
  4. 清晰的逻辑
  5. 真城赞美 


* Java & Android Interview git

  https://github.com/JsonChao/Awesome-Android-Interview
  https://github.com/crossoverJie/JCSprout

* ### AndroidGCD
  https://github.com/hermanliang/AndroidGCD

* ###  images are reloaded twice issue and solution
  https://github.com/nostra13/Android-Universal-Image-Loader/issues/376


* ### Senior Android Developer, you should be able to

  `handle the entire software development life cycle, end to end`  
  `lead others, or others look to you for guidance.`  
  `self manage your projects`  

* ### libcurl
		
  https://curl.haxx.se/libcurl/c/CURLOPT_WRITEDATA.html

  https://curl.haxx.se/libcurl/c/CURLOPT_WRITEFUNCTION.html 
   ->重点 The data passed to this function will not be zero terminated! 

  https://curl.haxx.se/libcurl/c/getinmemory.html

=======================================================================================================

* Boost程序库完全开发指南.pdf

  https://github.com/shihyu/boost/blob/master/books/Boost程序库完全开发指南.pdf

* Checkstyle/PMD/FindBugs

  https://github.com/novoda/gradle-static-analysis-plugin

* Capturing HTTP Requests with android device

* ping test to determine optimal mtu size on router linux
  
  https://www.sonicwall.com/en-us/support/knowledge-base/170504812146650

  http://muzso.hu/2009/05/17/how-to-determine-the-proper-mtu-size-with-icmp-pings

 
* chrome -> Use the light version of Outlook Web App

  修正方法：https://chrome.google.com/webstore/detail/owafull/kclknahgladfnmibdkpdeplkbjhkddoe/related


* Error: java.lang.SecurityException: Neither user 2000 nor current process has android.permission.INSTALL_PACKAGES

   _adb install xxxx.apk 出现以上错误,请先执行adb root


***


### W/View    ( 4606): requestLayout() improperly called by android.widget.XXXView ... during second layout pass: postinge
I fixed this issue by disabling fastScroll on the XXXView in the XML.
 android:fastScrollEnabled="false"
https://stackoverflow.com/questions/24598977/android-requestlayout-improperly-called

### segmentation fault on linux/unix
[segmentation fault on linux/unix](https://www.cyberciti.biz/tips/segmentation-fault-on-linux-unix.html)

### key keystore格式转pk8+x509.pem
[http://www.jianshu.com/p/3bd5c68cc44d](http://www.jianshu.com/p/3bd5c68cc44d)
[http://www.cnblogs.com/dirt2/p/6231977.html](http://www.cnblogs.com/dirt2/p/6231977.html)

### .pk8和.x509.pem通过脚本keytool-importkeypair转keystore
keytool-importkeypair -k ~/.android/debug.keystore -p android -pk8 platform.pk8 -cert platform.x509.pem -alias platform
[keytool-importkeypair](https://github.com/getfatday/keytool-importkeypair)

### 1. java.lang.IllegalArgumentException: Service Intent must be explicit: Intent { act=XXX (has extras) }
* [Service Intent must be explicit:](https://github.com/clarkehe/Android/wiki/Android(3):-Service-Intent-must-be-explicit-%E5%BC%82%E5%B8%B8%E8%A7%A3%E5%86%B3)

### 2. stopped state app can't receive BOOT_COMPLETED broadcast since Android 3.1
* [http://developer.android.com/about/versions/android-3.1.html#launchcontrols](https://developer.android.com/about/versions/android-3.1.html#launchcontrols)
* [http://stackoverflow.com/questions/17226410/android-boot-completed-not-received-when-application-is-closed](http://stackoverflow.com/questions/17226410/android-boot-completed-not-received-when-application-is-closed/19856367#19856367)
* [http://blog.csdn.net/sckgenius/article/details/30472463](http://blog.csdn.net/sckgenius/article/details/30472463)
* Solution: Core system app send self-define boot completed broadcast which will set flag : FLAG_INCLUDE_STOPPED_PACKAGES, of course we demand this broadcast receive app must be signed with the same signature or system app permission. (android:protectionLevel)
* [https://developer.android.com/guide/topics/manifest/permission-element.html#plevel](https://developer.android.com/guide/topics/manifest/permission-element.html#plevel)

### 3. [http://stackoverflow.com/questions/4128589/difference-between-activity-context-and-application-context](http://stackoverflow.com/questions/4128589/difference-between-activity-context-and-application-context)
[http://stackoverflow.com/questions/7298731/when-to-call-activity-context-or-application-context](http://stackoverflow.com/questions/7298731/when-to-call-activity-context-or-application-context)

### 4. android log 
[http://karimvarela.com/2012/06/12/android-how-to-include-line-numbers-class-names-and-method-names-in-your-log-statements/](http://karimvarela.com/2012/06/12/android-how-to-include-line-numbers-class-names-and-method-names-in-your-log-statements/)
[https://gist.github.com/ajju4455/249482420e3af34f2c75](https://gist.github.com/ajju4455/249482420e3af34f2c75)
[http://stackoverflow.com/questions/2849832/c-c-line-number](http://stackoverflow.com/questions/2849832/c-c-line-number)

### 5. java.util.ConcurrentModificationException
* [https://www.journaldev.com/378/java-util-concurrentmodificationexception#to-avoid-concurrentmodificationexception-in-multi-threaded-environment](https://www.journaldev.com/378/java-util-concurrentmodificationexception#to-avoid-concurrentmodificationexception-in-multi-threaded-environment)
* [Java Vector线程安全？](http://blog.csdn.net/zlp1992/article/details/50433778)
* [Vector 是线程安全的吗？](http://yuanfentiank789.github.io/2016/11/25/vectorsafe/)

### Difference between .keystore file and .jks file (keystore和jks有什么不同)
[Difference between .keystore file and .jks file](https://stackoverflow.com/questions/8985685/difference-between-keystore-file-and-jks-file)


***


### 9.synchronized method/statement方法及语句 

https://docs.oracle.com/javase/tutorial/essential/concurrency/locksync.html https://docs.oracle.com/javase/tutorial/essential/concurrency/syncmeth.html

### 8. Android Support Library

什么要提供Support Library？ 最主要的原因就是：为了能在低版本的Android系统上使用高版本的SDK才具有的新功能、新特性。比如，Fragment，ActionBar、Material Design风格等。
https://developer.android.com/topic/libraries/support-library/packages.html

### 7. 各个版本Gradle插件需要的对应的Gradle版本和Build Tools版本支持：
https://developer.android.com/studio/releases/gradle-plugin.html

### 6. 如何在android中的广播发送者和接收者中设置权限

https://www.thinbug.com/q/11770794
http://androidcookie.com/android-890.html

### 5. Why Does The Segmentation Fault Occur on Linux / UNIX Systems?

https://www.cyberciti.biz/tips/segmentation-fault-on-linux-unix.html


### 4.addr2line

addr2line在此：

~/Android/Sdk/ndk-bundle/toolchains/arm-linux-androideabi-4.9/prebuilt/linux-x86_64/bin/arm-linux-androideabi-addr2line

使用方法：

arm-linux-androideabi-addr2line -C -f -e obj/local/armeabi/libXXX.so <address>

原生代码崩溃问题的类型

https://source.android.com/devices/tech/debug/native-crash

***

### 3.  java.lang.IllegalArgumentException: parameter must be a descendant of this view
[preventing-catching-illegalargumentexception-parameter-must-be-a-descendant-of](https://stackoverflow.com/questions/7100555/preventing-catching-illegalargumentexception-parameter-must-be-a-descendant-of)

### 2. /data/local/tmp/tcpdump: open failed: EACCES (Permission denied)
[android-permission-denied-for-data-local-tmp](http://stackoverflow.com/questions/23424602/android-permission-denied-for-data-local-tmp)

[selinux-permission-denied-for-a-new-framework-service-in-android](http://stackoverflow.com/questions/30165852/selinux-permission-denied-for-a-new-framework-service-in-android)

> external/sepolicy/service.te or /external/sepolicy/service_contexts???

### 1. android-toast-message-is-not-showing

> http://stackoverflow.com/questions/20678436/android-toast-messages-not-working

> http://stackoverflow.com/questions/7803256/android-toast-message-is-not-showing
