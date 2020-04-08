

### 9.synchronized method/statement方法及语句 

https://docs.oracle.com/javase/tutorial/essential/concurrency/locksync.html https://docs.oracle.com/javase/tutorial/essential/concurrency/syncmeth.html

### 8. Android Support Library

什么要提供Support Library？ 最主要的原因就是：为了能在低版本的Android系统上使用高版本的SDK才具有的新功能、新特性。比如，Fragment，ActionBar、Material Design风格等。
https://developer.android.com/topic/libraries/support-library/packages.html

### 7. 各个版本Gradle插件需要的对应的Gradle版本和Build Tools版本支持：
https://developer.android.com/studio/releases/gradle-plugin.html

### 6. 如何在android中的广播发送者和接收者中设置权限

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
