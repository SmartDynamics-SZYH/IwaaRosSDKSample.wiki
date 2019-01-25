​	安卓新增的API需要在libs新增XHApi.jar，对应XHApiManager类。使用方法，直接new出对象：

```java
	XHApiManager xhApiManager = new XHApiManager();
```

##  关机重启

### 关机

```java
xhApiManager.XHShutDown();
```

### 重启

```java
xhApiManager.XHReboot();
```

##  假休眠

### 设置关闭或者熄灭屏幕

```java
//参数enable:true表示亮屏，false表示关屏
xhApiManager.XHOpenOrCloseLCD(boolean enable);
```

### 设置关闭或开启声音

```java
//参数enable:true表示静音模式,false正常模式
//参数value:0板卡静音，1：关HDMI声音，2：全部静音。
xhApiManager.XHAudioOpenOrClose(boolean enable,int value);
```

例子：

```java
//假休眠,关屏幕，关板卡声音
xhApiManager.XHOpenOrCloseLCD(false);
xhApiManager.XHAudioOpenOrClose(true, 0);

//唤醒亮屏，开启声音
xhApiManager.XHOpenOrCloseLCD(true);
xhApiManager.XHAudioOpenOrClose(false, 0);
```



##  静默安装卸载

### 静默安装

```java
//参数filePath: APK所在的完整路径，如“/mnt/sdcard/demo.apk”
//参数pkgname : APK的包名
xhApiManager.XHInstallOnBackground(String filePath,String pkgname);
```

### 静默卸载

```java
//参数pkgname : APK的包名
xhApiManager.XHUninstallOnBackground(String pkgname);
```

##  显示或隐藏状态栏

```java
//参数enable: true表示显示，false表示隐藏
xhApiManager.XHShowOrHideStatusBar(boolean enable);
```

##  固件升级

固件或者差分包可以实现用API升级。升级文件必须下载到“本地目录、U盘或者TF卡”的根目录，再调用下方API升级。

```java
xhApiManager.XHLocalSystemUpdating();
```

