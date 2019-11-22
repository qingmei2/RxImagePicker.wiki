## 版本说明

**RxImagePicker**目前分为2个主要版本：

*  2.x版本:   `Kotlin`实现，支持`AndroidX`和`RxJava2`；
*  **3.x版本:   `Kotlin`实现，支持`AndroidX`和`RxJava3`**
---
<a id="migrate_guidance"></a>
## 迁移到3.x版本

> 编写中

----
<a id="3.0.0"></a>
## Version：3.0.0-beta02 (Update: 2019/ 11/ 22)

>  `2.5.2` 版本中修复了部分已知bug，**API并未发生变动，请放心升级**。

* **Feature**：项目的依赖同步迁移至`RxJava3`.
* **Feature** : 提供了对 Android Q 系统的支持.
* **Fix**：修复了在Android Q 设备上运行时会导致崩溃的BUG.
* **Fix**：选中图片时可能会导致的bug. [#67](https://github.com/qingmei2/RxImagePicker/issues/67),[#55](https://github.com/qingmei2/RxImagePicker/issues/55) 
* **Fix**：依赖知乎或者微信主题时，`app_name`的资源冲突导致显示错误的bug. [#65](https://github.com/qingmei2/RxImagePicker/issues/65) 
* Prefs： 优化sample和项目结构.

感谢 [SunnyQjm](https://github.com/SunnyQjm) 的代码贡献.  
感谢 [cocomikes](https://github.com/cocomikes) 反馈的bug，并贡献对应的PR.

## ~Version：3.0.0-beta01 (Update: 2019/ 7/ 12)~
> 版本已更新，请勿依赖
## ~Version：3.0.0-alpha03 (Update: 2019/ 7/ 12)~
> 版本已更新，请勿依赖
## ~Version：3.0.0-alpha02 (Update: 2019/ 7/ 12)~  
> 版本已更新，请勿依赖.
## ~Version：3.0.0-alpha01 (Update: 2019/ 7/ 9)~
> 版本已更新，请勿依赖.