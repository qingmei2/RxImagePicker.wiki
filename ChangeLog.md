<a id="0.3.0"></a>

## Version：0.3.0 (Update: 2018/5/27)

> 0.3.0的升级调整了API,升级时请注意 **向下兼容警告**

* **Remove** ：移除了 @AsBitmap/@AsUri/@File的 **返回值类型注解**，以及相关函数，目前RxImagePicker默认只返回Uri类型的数据。(**向下兼容警告!,请在升级后的代码中，将接口的返回值泛型调整为Uri，并移除该类型注解的引用**)
* **Fix** : 修正了因图片过大，导致OOM的问题，详见 [#6](https://github.com/qingmei2/RxImagePicker/issues/6)。
* **Fix** : 修正了接口方法配置@AsBitmap的返回值时，选择视频文件，导致应用崩溃的情况。
* **Update** : 优化Sample，移除Java8的 **lambda表达式** 以及 **方法引用** 的代码。