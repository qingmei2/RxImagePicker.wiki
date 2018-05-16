## RxImagePicker

## 概述

[RxImagePicker](https://github.com/qingmei2/RxImagePicker) 是一个Android项目中实现 **图片选择** 的库，它 **灵活** 且 **可高度定制**，并且支持 **RxJava**。

RxImagePicker的起源请参考我的 [这篇文章](https://www.jianshu.com/p/fecf3a13e615) ，我花了一些时间整理出来这个库，并提供了快速实现 **仿微信图片选择** 和 **知乎风格图片选择** 的UI支持，但它们 **并不重要** ，因为每个APP的业务需求是不同的。

[RxImagePicker](https://github.com/qingmei2/RxImagePicker) 更应该做到的是（或者说我心目中一个优秀的架构应该做到的），**灵活** ——无论是UI层还是业务层，一旦和目前项目的需求有了冲突（修改或者添加），开发者考虑的不应该是“这个库实现不了，干脆换一个库吧”或者“不管这个库，我去再单独实现一个”，而是，**基于同一个图片选择框架，修改或者添加对应配置的接口**。