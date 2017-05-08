# 1 配置开发环境

<a name="1.1"></a>
## 1.1 SDK集成

1.集成源码

- 直接Clone项目代码，将`OneNETSDK`模块导入到自己的项目中
- 本项目使用的AFNetWorking已重新命名，不会对已有的AFNetWorking产生冲突

![](https://github.com/cm-heclouds/IOSSDK/blob/master/screenshots/10.png)

2.cocoapods中集成

推荐使用这种方式集成

```
pod 'OneNETSDK', '~> 2.0.0'
```

<a name="1.2"></a>
## 1.2 初始化

SDK在使用相应的API前需要进行初始化工作，需要在应用自定义的Application中增加如下代码

```
[OneNETSDK setAPIKey:"apikey"];
```
其中value的值为OneNET开发者中心创建的产品apikey

![](https://github.com/cm-heclouds/AndroidSDK/wiki/img/1/2.png)

关于如何创建产品和获取apikey的文档，开发者可以参考OneNET开发文档[快速开始](http://www.heclouds.com/doc/art243.html#66)和[接入帮助](http://www.heclouds.com/doc/art79.html#29)

- 设置SDK访问的服务器地址

OneNET默认的API服务器地址为`api.heclouds.com`，但是有些移动的省公司使用了自己的服务器，如福建公司的API服务器地址为`api.fj.cmcconenet.com`，所以SDK的API地址做成了可配置的，需要调用如下代码

```
[OneNETSDK setBaseURL:"url"];
```

<a name="1.3"></a>
## 1.3 系统要求

- SDK运行要求：iOS 7 及以上
- Sample运行要求：iOS 8 及以上

<a name="1.4"></a>
## 1.4 使用须知

- v2.0版本完全重写了SDK，API根据[OneNET RESTful文档](http://www.heclouds.com/doc/art262.html#68)做了相应的增减，API与原有不兼容，请使用了v1.x版本的开发者慎重升级。