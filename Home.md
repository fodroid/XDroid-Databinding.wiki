Welcome to the XDroid-Databinding wiki!

XDroid-Databinding是XDroid Android快速开发框架的Databinding版本，其使用方式类似于XDroid，大部分源码也来自XDroid。由UI、Cache、Event、ImageLoader、Kit、Log、Router、Net等几个部分组成。
### 如果你对Databinding还不是了解，建议先学习一下相关的知识。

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

将`library`作为依赖库，在您的app module 中 添加如下依赖:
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
### XActivity

项目的Activity可直接继承XActivity，也可重新写一个基类Activity并让其继承XActivity，子类Activity必须实现这四个方法：
``` java
    void initData(Bundle savedInstanceState);       //初始化数据

    void setListener();                 //设置事件监听

    int getLayoutId();                  //设置布局资源文件id

    boolean useEventBus();              //是否使用eventbus
```
这些类的定义在UiCallback接口中，若要进行修改，可直接修改此类。 XActivity中还实现了UiDelegate，实现常用的公共方法，在子类中可直接使用。其中还实现了`databinding`方法，通过`getBinding`得到`ViewDataBinding`。
```java
   getBinding().viewPager.setAdapter(adapter);
   getBinding().viewPager.setOffscreenPageLimit(3);
   getBinding().tabLayout.setupWithViewPager(getBinding().viewPager);
```


### XFragment

`XFragment`的实现与`XActivity`一致，为了方便的对`Fragment`和`Activity`进行切换，也就是只需要修改继承父类，就可改变`Fragment`&`Activity`的归属。其使用方法与`XActivity`是一致的。

### XLazyFragment

`XLazyFragment`实现了懒加载，其使用方式与`XFragment`一致。

### UiDelegate

`UiDelegate`是一个接口，封装了一些常见的公共方法，供`XActivity`、`XFragment`、`XLazyFragment`的子类使用，其定义如下：
```java
public interface UiDelegate {

    void resume();
    void pause();
    void destory();

    void visible(boolean flag, View view);
    void gone(boolean flag, View view);
    void inVisible(View view);

    void toastShort(String msg);
    void toastLong(String msg);

}
```
`XDroid`中内置了`UiDelegateBase`实现类。当然你也可以根据需求在此基础上定义自己的接口进行扩展。

### SimpleRecBindingViewHolder
```java
public class GanhuoAdapter extends SimpleRecAdapter<GankResults.Item,
        SimpleRecBindingViewHolder<AdapterGanhuoBinding>> {

    public static final int TAG_VIEW = 0;

    public GanhuoAdapter(Context context) {
        super(context);
    }

    @Override
    public SimpleRecBindingViewHolder newViewHolder(View itemView) {
        return new SimpleRecBindingViewHolder(itemView);
    }

    @Override
    public int getLayoutId() {
        return R.layout.adapter_ganhuo;
    }

    @Override
    public void onBindViewHolder(final SimpleRecBindingViewHolder<AdapterGanhuoBinding> holder, final int position) {
        final GankResults.Item item = data.get(position);
        holder.getBinding().setItem(item);
        holder.itemView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (getSimpleItemClick() != null) {
                    getSimpleItemClick().onItemClick(position, item, TAG_VIEW, holder);
                }
            }
        });
    }

}
```

<a name="3"></a>
# Event篇
事件订阅，对应包`event`

使用事件订阅，需要重写`XActivity`、`XFragment`或者`XLazyFragment`的`useEventBus`方法，当返回true时，表示使用事件订阅。
```java
@Override
public boolean useEventBus() {
    return false;
}
```
***EventBus的使用***

XDroid中内置实现了EventBus，使用时只需要调用
```java
BusFactory.getBus().register(this);
```
`XActivity`&`XFragment`已经有默认实现，无需额外调用。

`EventBus`使用最新的3.0，去了解详情[EventBus](https://github.com/greenrobot/EventBus)
需要说明的是: 事件类需要实现IEvent接口

事件发送：
```java
BusFactory.getBus().register(new MsgEvent());
```
<a name="4"></a>
# Net篇
网络请求目前基于`okhttputils`，详细说明请前往：[https://github.com/hongyangAndroid/okhttputils](https://github.com/hongyangAndroid/okhttputils)

<a name="5"></a>
# XDroid-Base篇
其他使用请参照XDroid-Base，详细说明请前往[wiki](https://github.com/fodroid/XDroid-Base/wiki)。