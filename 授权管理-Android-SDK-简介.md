1. Megvii License Manager Android SDK 项目简介
===

* 本项目对 [Face++](https://www.faceplusplus.com.cn/) 授权管理 SDK 进行了封装，是一套基于armv7、arm64处理器设备的应用程序接口；
* 项目提供了 project 源码，方便集成开发 Face++ 相关的联网授权 SDK，也便于开发者在此基础上做出修改；
* Face++ 授权管理 SDK 为 C 接口的 SDK，封装后的 SDK 为 Java(Android) 接口，方便 Android 开发者集成和使用。

2. 适用对象
===

* 本项目提供的 SDK 接口需要使用者有一定的 Android 编程基础，并且对 Android NDK 有所了解；
* 项目本身是一个 Android Studio 工程，可以导出 aar 包，也可以导出 jar + *.so 包提供 Eclipse 用户使用；
* 开发者也可以在本 Git Repo 的 release 版本中找到已经编译好的 [联网授权版本](https://github.com/FacePlusPlus/MegviiLicMgr-Android-SDK/releases) SDK 的 aar 或 jar 包；
* 如果再 SDK 的开发和使用中遇到问题，欢迎加入 Face++ 讨论群与诸多高手一同探讨（QQ群:152169097）。

3. SDK 兼容性
===

* 本 SDK 适用于 Android 4.0(API 14) 及以上版本；
* 本 SDK 仅用于对其他 SDK 的联网授权，对设备性能无要求，具体设备要求参看其他 Face++ 的 SDK。
