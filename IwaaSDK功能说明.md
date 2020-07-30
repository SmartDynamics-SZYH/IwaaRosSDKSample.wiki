          IwaaRosSDK主要是用来控制机器人各个功能模块的API。

***

### [1.机器人ROS模块](https://github.com/SmartDynamics-SZYH/IwaaRosSDKSample/wiki/机器人Ros模块)
​	  该模块即MCU（主控板和舵机），安卓板与MCU以串口方式连接，通过自定义通信协议串口通信，最终控制机器人基础硬件、电气等相关的功能。
1. 主控板
		  主控板是机器人电池、运动、红外、充电过程、电源管理、超声波、超宽带的控制核心板。
2. 舵机板
​         舵机板是机器人灯光、头部舵机、手臂舵控制核心板。
### [2.机器人导航模块](https://github.com/SmartDynamics-SZYH/IwaaRosSDKSample/wiki/机器人导航模块)

​	 安卓与Linux工控机在局域网内，通过路由器WLAN相连接。Linux工控机开启导航服务端，安卓作为客户端，通过自定义导航协议，双发互相通信。Linux服务端根据安卓发出的指令处理导航业务。



### [3.人脸识别模块](https://github.com/SmartDynamics-SZYH/IwaaRosSDKSample/wiki/人脸识别模块)
​	  该模块是安卓与离线人脸识别盒子模块以局域网通信来处理人脸检测和识别业务；



### [4.六麦核心板模块](https://github.com/SmartDynamics-SZYH/IwaaRosSDKSample/wiki/六麦核心板模块)
​	 该模块是安卓与六麦核心板模块以IIC方式通信来处理麦相关业务。

### [5.在线升级模块](https://github.com/SmartDynamics-SZYH/IwaaRosSDKSample/wiki/在线升级模块)

​	 该模块是用来处理在线升级业务。可以升级MCU各个模块和安卓系统，其中MCU各个模块升级需要机器人ROS模块MCU升级接口的配合完成，安卓系统升级需要安卓系统新增API模块配合。

### [6.安卓系统API](https://github.com/SmartDynamics-SZYH/IwaaRosSDKSample/wiki/安卓系统API模块)

​	 安卓系统新增的API，主要用于关机安卓系统、重启系统、静默安装APK、卸载App以及导航栏的隐藏和显示。兼容了RK3288和RK3399。

### [7.外设模块](https://github.com/SmartDynamics-SZYH/IwaaRosSDKSample/wiki/外设模块)

​	 即金属键盘和社保卡模块，该模块挂载到一个Windows PC工控机上，安卓与Windows版本工控机网络通信，处理外设模块的业务。

###[8.日志相关]()
        
        SDK默认有日志输出，默认有保存日志到sdcard，路径：/sdcard/robotlog/您app包名/。保存时间7天。
        可以在调用RobotRosApi.get().init()方法后调用如下代码设置SDK log输出.
        ```java
               RLog.Config conf =  RLog.getConfig();
               conf.setConsoleSwitch(true); //是否Logcat输出
               conf.setLog2FileSwitch(true); //是否保存到文件
        ```

