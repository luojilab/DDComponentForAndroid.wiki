kotlin组件的配置与Java组件基本是一致的，主要区别在apt的命令上有点区别

## 组件添加必要的依赖
在组件的build.gradle中添加依赖
```gradle
apply plugin: 'com.dd.comgradle'
apply plugin: 'kotlin-android'
apply plugin: 'kotlin-kapt'
apply plugin: 'kotlin-android-extensions'
```
```gradle
kapt 'com.luojilab.ddcomponent:router-anno-compiler:1.0.0'
```
同时添加
```gradle
kapt {
    arguments {
        arg("moduleName", project.getName())
    }
}
```
## 注册组件到UIRouter中
在组件的声明周期类ApplicationLike中，添加注册和反注册代码
```kotlin
class KotlinApplike : IApplicationLike {
    val uiRouter = UIRouter.getInstance()
    override fun onCreate() {
        uiRouter.registerUI("kotlin")
    }
    override fun onStop() {
        uiRouter.unregisterUI("kotlin")
    }
}
```

## 目标页面添加注解
首先在跳转的目的Activity上添加RouteNode注解
```kotlin
@RouteNode(path = "/shareMagazine", desc = "分享杂志页面")
class ShareMessageActivity : Activity() {
```
如果需要传入参数，在具体的参数定义上增加Autowired注解：
```java
    @Autowired(name = "bookName")
    @JvmField
    var magazineName: String? = null

    @Autowired
    @JvmField
    var author: Author? = null
```
注意此处的参数需要设置为非private，否则编译会直接报错

其他配置与Java组件一致，参见[UI跳转](https://github.com/luojilab/DDComponentForAndroid/wiki/UI%E8%B7%B3%E8%BD%AC)