​	安卓系统新增的API，主要用于关机安卓系统、重启系统、静默安装APK、卸载App以及导航栏的隐藏和显示。兼容了RK3288和RK3399；RK3399必须要初始化，RK3288可以不用。建议在Application子类中初始化。

```java
	RobotAndroidApi.get().init(Context context);
```

##  关机重启

```java
//安卓系统关机
RobotAndroidApi.get().androidShutdown();
//安卓系统重启
RobotAndroidApi.get().androidReboot();
```

##  静默安装卸载

```java
//静默安装
//参数filePath: APK所在的完整路径，如“/mnt/sdcard/demo.apk”
//参数pkgname : APK的包名
RobotAndroidApi.get().installOnBackground(String filePath,String pkgname);

//静默卸载
//参数pkgname : APK的包名
RobotAndroidApi.get().uninstallOnBackground(String pkgname);
```

##  显示或隐藏状态栏

```java

//显示导航栏
RobotAndroidApi.get().showStatusBar();

//隐藏导航栏
RobotAndroidApi.get().hideStatusBar();

```

##  固件升级

固件或者差分包可以实现用API升级。升级文件必须下载到“本地目录”的根目录，再调用下方API升级。【RK3399为自动检测升级，暂不支持】

```java

RobotAndroidApi.get().localSystemUpdating();

```

