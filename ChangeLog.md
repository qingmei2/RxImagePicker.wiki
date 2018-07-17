## 分支说明

**RxImagePicker**目前分为2个版本，分别为1.x版本和2.x版本：

*  1.x版本:   Java实现，目前稳定，最新版本号0.4.0；
*  2.x版本:   Kotlin实现，**接下来会是主要的开发分支**，最新版本号2.1.1；

请注意，**无论是哪个版本，都可以通过Java代码实现**，详情请参考sample源码。

----

<a id="2.1.1"></a>
## Version：2.1.1 (Update: 2018/ 7/ 17)

> **API并未发生变动，请放心升级**。

* **Refactor** : **重构,最新版本的编程语言Java -> Kotlin。**
* **Remove**   : **2.x版本中，底层Dagger的依赖及相关文件被移除，库本身相比1.x版本更轻，减少额外的依赖成本。**
* **Update** : 优化Sample，提供了Java的实现方式代码和Kotlin的实现方式代码。

> 2.1.1版本为Kotlin重构后2.x的基础版本，该版本相比1.x中的版本，API并未发生变动，方便开发者选择性升级。

----

<a id="0.4.0"></a>
## Version：0.4.0 (Update: 2018/6/8)

> 0.4.0的升级调整了API,升级时请注意 **【向下兼容警告】**

* **Add** : 添加 **Result** 实体类和 **Functions**函数，用于包装选择结果的 **Uri** 以及发送/接收ExtraData。
* **Add** : 微信主题添加 **选择原图** 的扩展数据接口，并更新对应界面的UI,详细使用请参考Sample的微信主题界面。
* **Refactor** : 重构默认的返回值，目前RxImagePicker默认返回 **Result** 类型的数据(**【向下兼容警告!】** 请在升级后的代码中，将接口的返回值泛型调整为Result，并在subscribe()中进行对应的处理)。
* **Refactor** : 现在，GlideEngine被恰当地移动到 **微信主题** 和 **知乎主题** 中了。
* **Update** : 优化Sample。

----
<a id="0.3.0"></a>
## Version：0.3.0 (Update: 2018/5/27)

> 0.3.0的升级调整了API,升级时请注意 **【向下兼容警告】**

* **Remove** ：移除了 @AsBitmap/@AsUri/@File的 **返回值类型注解**，以及相关函数，目前RxImagePicker默认只返回Uri类型的数据(**【向下兼容警告!】** 请在升级后的代码中，将接口的返回值泛型调整为Uri，并移除该类型注解的引用)。
* **Fix** : 修正了因图片过大，导致OOM的问题，详见 [#6](https://github.com/qingmei2/RxImagePicker/issues/6)。
* **Fix** : 修正了接口方法配置@AsBitmap时，选择视频文件，导致应用崩溃的问题。
* **Fix** : 修正了接口方法配置@AsFile时，生成本地缓存文件导致程序体积不断变大的问题。
* **Update** : 优化Sample，移除Java8的 **lambda表达式** 以及 **方法引用** 的代码。
