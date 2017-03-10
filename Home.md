Welcome to the XDroid-Databinding wiki!

XDroid-Databinding是XDroid Android快速开发框架的Databinding版本，其使用方式类似于XDroid，大部分源码也来自XDroid。由UI、Cache、Event、ImageLoader、Kit、Log、Router、Net等几个部分组成。

<a name="1"></a>
# 特性

**XDroid-Databinding**主要有这些特性：

* 基于MVC，可快速切换到MVP
* 提供`XActivity`、`XFragment`等基类，可快速进行开发
* 完整封装XRecyclerView，可实现绝大部分需求
* QTContentLayout、XRecyclerContentLayout实现loading、error、empty、content四种状态的自由切换
* 内置了`EventBus`，可自由切换到其他事件订阅库
* 默认使用`okhttputils`作为api请求，可任性切换retrofit等其他库
* 引入三方库极少
* 使用Google官方Databinding
* 基于XDroid-Base，包含常用的快速开发工具类。
* 提供`SimpleRecAdapter`、`SimpleListAdapte`、`XRecyclerAdapter`、`XListAdapter`等基类
* 实现了Memory、Disk、SharedPreferences三种方式的缓存，可自由扩展
* 内置`Glide`，可自由切换其他图片加载库
* 可输出漂亮的`Log`，支持Json、Xml、Throwable等，蝇量级实现
* 内置链式路由
* 内置`Toast`工具类
* 内置常用工具类：`package`、`random`、`file`...,提供的都是非常常用的方法
* 内置加密工具类 `XCodec`，你想要的加密姿势都有


# Get Started

首先在您的app module 中 添加如下依赖: 
```groovy
android {
    dataBinding {
        enabled true
    }
}
```
### 方式一使用，仅需四步：

#### step1  

clone 'XDroid-Base'库到本地:
```groovy
git clone https://github.com/fodroid/XDroid-Databinding.git
```

#### step2

将`xdroidbase`作为依赖库，在您的app module 中 添加如下依赖:
```groovy
compile project(':library')
```

#### step3

拷贝`conf.gradle`到您的项目根目录，并修改项目gradle文件下引入：
```groovy
apply from: "conf.gradle"
```

并添加:

```groovy
allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }
    }
}
```

### 第二种方式，通过JitPack引入

#### step1 在根目录的gradle文件中配置:
```groovy
allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }
    }
}
```

#### step2 添加依赖:
```groovy
dependencies {
	        compile 'com.github.fodroid:XDroid-Databinding:v1.3'
}
```

<a name="2"></a>
# Base篇


<a name="3"></a>
# Event篇


<a name="4"></a>
# Net篇


<a name="5"></a>
# XDroid-Base篇
其他使用请参照XDroid-Base，详细说明请前往[wiki](https://github.com/fodroid/XDroid-Base/wiki)。