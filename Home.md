# RxImagePicker

## 概述

[RxImagePicker](https://github.com/qingmei2/RxImagePicker) 是一个Android项目中实现 **图片选择** 的库，它 **灵活** 且 **可高度定制**，并且支持 **RxJava**。

RxImagePicker的起源请参考我的 [这篇文章](https://www.jianshu.com/p/fecf3a13e615) ，我花了一些时间整理出来这个库，并提供了快速实现 **仿微信图片选择** 和 **知乎风格图片选择** 的UI支持，但它们 **并不重要** ，因为每个APP的业务需求是不同的。

[RxImagePicker](https://github.com/qingmei2/RxImagePicker) 更应该做到的是（或者说我心目中一个优秀的架构应该做到的），**灵活** ——无论是UI层还是业务层，一旦和目前项目的需求有了冲突（修改或者添加），开发者考虑的不应该是“这个库实现不了，干脆换一个库吧”或者“不管这个库，我去再单独实现一个”，而是，**基于同一个图片选择框架，修改或者添加对应配置的接口**。

## 特性

#### 功能性的支持

- [x] Android Camera拍照 
- [x] Android 图片选择
- [x] 以响应式数据流的格式返回数据（支持Observable/Flowable/Single/Maybe）
- [x] 动态配置响应式数据流的数据类型（File,Bitmap,或是Uri）

#### UI的支持

- [x] 系统级别图片选择器
- [x] 知乎主题图片选择器
- [x] 微信主题图片选择器
- [x] 通过 **自定义** 实现对应的接口，展示 **任意式样** 的图片选择器

## 使用须知

* 框架默认开发者对 [RxJava](https://github.com/ReactiveX/RxJava) 有一定的基础
* 框架默认开发者对有一定的 **Android** 开发基础
* 框架本身并没有添加权限相关的代码，使用时需要开发者提前进行 **对应权限的请求处理**

## Libraries

在[RxImagePicker](https://github.com/qingmei2/RxImagePicker) 的设计过程中，我参考了很多的三方库，它们源码中优秀的  **设计思想** 或者 **架构设计** ，都给与了我很大的启示，在此感谢它们，感谢诸多开源爱好者前辈们的无私精神：

* [Retrofit:Type-safe HTTP client for Android and Java by Square, Inc. ](https://github.com/square/retrofit)  
   Retrofit是聚集了诸多优秀的 **设计模式** 和 **架构思想** 于一身的库，它将复杂多样的 **网络请求** 需求转换成了接口供开发者配置，我认为RxImagePicker也可以这样做。