欢迎使用得到组件化方案，请在使用前阅读系列文章：

原理解释[Android彻底组件化方案实践](http://www.jianshu.com/p/1b1d77f58e84)

demo解读[Android彻底组件化demo发布](http://www.jianshu.com/p/59822a7b2fad)

代码隔离[Android彻底组件化-代码和资源隔离](http://www.jianshu.com/p/c7459b59dcd5)

UI跳转 [Android彻底组件化—UI跳转升级改造](https://www.jianshu.com/p/03c498e05a46)

使用ARouter [android彻底组件化—UI跳转升级改造](https://www.jianshu.com/p/aa17cf4b2dca)

项目改造的大流程：
![项目改造的大流程](https://github.com/luojilab/DDComponentForAndroid/blob/master/%E5%BE%97%E5%88%B0%E7%BB%84%E4%BB%B6%E5%8C%96%E6%94%B9%E9%80%A0%E5%A4%A7%E6%B5%81%E7%A8%8B%20%20%20by%20leobert.png)
按照大流程逐步了解细节，_版本库中有原始图片_。

## 单独调试和集成调试
每个组件都支持单独调试，同时也可以集成其他组件中进行集成调试，在单独和集成调试之间不需要修改组件的属性
#### 单独调试
添加runalone文件夹，里面可以配置单独运行需要的Application类以及入口Activity等代码

然后在AS的窗口中直接选择要调试的组件，点击run就可以运行

![随意的调试切换](http://upload-images.jianshu.io/upload_images/6650461-cabaa38ecd2e6a97.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 集成其他组件
如果要集成其他组件，只需要在组件的gradle.properties中添加对应组件的module名即可
```
debugComponent=readercomponent,sharecomponent
compileComponent=readercomponent,sharecomponent
```
分别对应debug和release两种模式

注意：在修改gradle.properties之外，需要先sync一下才可以生效

## 如何进行组件间数据传输

[数据交互](https://github.com/luojilab/DDComponentForAndroid/wiki/1%E3%80%81%E7%BB%84%E4%BB%B6%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92)

## 如何进行组件间UI跳转

[UI跳转](https://github.com/luojilab/DDComponentForAndroid/wiki/2%E3%80%81UI%E8%B7%B3%E8%BD%AC)

## 如何兼容Arouter

demo中有分支master-arouter，具体示例了如何使用Arouter

[如何使用ARouter](https://github.com/luojilab/DDComponentForAndroid/wiki/3%E3%80%81%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8ARouter)

## kotlin组件如何配置

kotlin组件的配置与Java组件基本是一致的，主要区别在apt的命令上有点区别

[kotlin组件配置](https://github.com/luojilab/DDComponentForAndroid/wiki/4%E3%80%81kotlin%E5%A6%82%E4%BD%95%E9%85%8D%E7%BD%AE)


## 官方讨论群
DDComponent的讨论群，群号693097923，欢迎大家加入：

![进群请扫码](http://upload-images.jianshu.io/upload_images/6650461-45da9dd9dc2a79b2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
