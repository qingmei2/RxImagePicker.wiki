# RxImagePicker

## 概述

[RxImagePicker](https://github.com/qingmei2/RxImagePicker) 是一个Android项目中实现 **图片选择** 的库，它 **灵活** 且 **可高度定制**，并且支持 **RxJava**。

RxImagePicker的起源请参考我的 [这篇文章](https://www.jianshu.com/p/fecf3a13e615) ，我花了一些时间整理出来这个库，并提供了快速实现 **仿微信图片选择** 和 **知乎风格图片选择** 的UI支持，但它们 **并不重要** ，因为每个APP的业务需求是不同的。

[RxImagePicker](https://github.com/qingmei2/RxImagePicker) 更应该做到的是（或者说我心目中一个优秀的架构应该做到的），**灵活** ——无论是UI层还是业务层，一旦和目前项目的需求有了冲突（修改或者添加），开发者考虑的不应该是“这个库实现不了，干脆换一个库吧”或者“不管这个库，我去再单独实现一个”，而是，**基于同一个图片选择框架，修改或者添加对应配置的接口**。

## 特性

### 功能性的支持

- [x] Android Camera拍照 
- [x] Android 图片选择
- [x] 以响应式数据流的格式返回数据（支持Observable/Flowable/Single/Maybe）
- [x] 动态配置响应式数据流的数据类型（File,Bitmap,或是Uri）

### UI的支持

- [x] 系统级别图片选择器
- [x] 知乎主题图片选择器
- [x] 微信主题图片选择器
- [x] 通过 **自定义** 实现对应的接口，展示 **任意式样** 的图片选择器

## 使用须知

* 框架默认开发者对 [RxJava](https://github.com/ReactiveX/RxJava) 有一定的基础
* 框架默认开发者对有一定的 **Android** 开发基础
* 框架本身并没有添加权限相关的代码，使用时需要开发者提前进行 **对应权限的请求处理**

## 如何使用

请点击本页面右边 SlideBar中所展示的内容，开始 RxImagePicker的教程,或者点击下方的链接：

- [开发准备](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%8F%91%E5%87%86%E5%A4%87)
   - 1 [添加依赖](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%8F%91%E5%87%86%E5%A4%87/#1)
   - 2 [配置权限](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%8F%91%E5%87%86%E5%A4%87/#2)
- [开始使用](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8)
   - 1 [快速实现](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#1)
     - 1.1 [系统相机和相册](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#1.1)
     - 1.2 [微信图片选择器](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#1.2)
     - 1.3 [知乎图片选择器](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#1.3)
     - 1.4 [自定义图片选择器](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#1.4)
   - 2 [进阶使用](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2)
     - [设计思想](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.0)
     - 2.1 [行为注解](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.1)
         - 2.1.1 [@Gallery](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.1.1)
         - 2.1.2 [@Camera](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.1.2)
     - 2.2 [数据类型注解](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.2)
         - 2.2.1 [@AsFile](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.2.1)
         - 2.2.2 [@AsBitmap](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.2.2)
         - 2.2.3 [@AsUri](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.2.3)
     - 2.3 [RxImagePicker.Builder](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.4)
     - 2.4 [ICustomPickerView接口](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.4)
     - 2.5 [ICustomPickerConfiguration接口](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.5)
     - 2.6 [实现完全自定义UI](https://github.com/qingmei2/RxImagePicker/wiki/%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8/#2.6)

## 参考

在 [RxImagePicker](https://github.com/qingmei2/RxImagePicker) 的设计过程中，我参考了很多的三方库，它们源码中优秀的  **设计思想** 或者 **架构设计** ，都给与了我很大的启示，在此深表感谢，感谢诸多开源爱好者前辈们的无私精神：

* [Retrofit:Type-safe HTTP client for Android and Java by Square, Inc. ](https://github.com/square/retrofit)  
	Retrofit是聚集了诸多优秀的 **设计思想** 和 **架构设计** 于一身的库，它将复杂多样的 **网络请求** 需求转换成了接口供开发者配置，我认为RxImagePicker也可以这样做。

* [RxJava:a library for composing asynchronous and event-based programs using observable sequences for the Java VM.](https://github.com/ReactiveX/RxJava)    
	一个在 Java VM 上使用可观测的序列来组成异步的、基于事件的程序的库, 随着程序逻辑变得越来越复杂，它依然能够保持简洁。它是构成RxImagePicker的 **基础组件** 。

* [RxAndroid:RxJava bindings for Android](https://github.com/ReactiveX/RxAndroid)  
	RxJava的一个扩展库，更好的兼容了Android特性，比如主线程，UI事件等。它是构成RxImagePicker的 **基础组件** 。

* [RxImagePicker:Android. Pick image from camera or gallery using RxJava2](https://github.com/MLSDev/RxImagePicker)   
* [RxPermissions:Android runtime permissions powered by RxJava2](https://github.com/tbruyelle/RxPermissions)  	
* [RxLifecycle:Lifecycle handling APIs for Android apps using RxJava](https://github.com/trello/RxLifecycle)    
	这三个优秀的RxJava拓展库，在数据的传递方案上，给与了我很大的启示。
* [RxCache:Reactive caching library for Android and Java](https://github.com/VictorAlbertos/RxCache)	  
	优秀的RxJava拓展库，用于处理RxJava的数据缓存，库底层通过Dagger完成对配置的处理，我借鉴在了RxImagePicker中。
* [Dagger2：A fast dependency injector for Android and Java.](https://github.com/google/dagger)	  
	Google优秀的依赖注入框架，它是构成RxImagePicker的 **基础组件** 。
* [Matisse:A well-designed local image and video selector for Android](https://github.com/zhihu/Matisse)	 
	知乎开源，优秀的Android图片选择库，拥有非常 **Material Design** 的设计。在RxImagePicker中，Matisse被抽出来放入了RxImagePicker_Support，成为了 **UI层的基础组件** 。
	