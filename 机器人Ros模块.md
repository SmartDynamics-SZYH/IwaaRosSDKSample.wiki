	  该模块是与主控板、舵机板和表情屏板的通信，控制机器人各个模块。

​	一、主控板

​		主控板是机器人电池、运动、红外、充电过程、电源管理、超声波、超宽带的控制核心板。

   二、舵机板

​		舵机板是机器人灯光、头部舵机、手臂舵控制核心板。

   三、表情屏板

​               表情屏板是机器人的脸部表情的控制核心板

​      机器人ROS模块在IwaaRosSDK中对应的是RobotRosApi类，使用该模块之前，需要初始化，建议在Application子类中：

```java
    //初始化RobotRosApi
   RobotRosApi.get().init(getApplicationContext(), new InitListener() {
       @Override
       public void onInit() {
           Log.i(TAG, "onInit: ");
       }
       @Override
       public void onReConnect() {
           Log.i(TAG, "onReConnect: ");
       }
   });
```

使用结束之后，需要销毁：

```java
   //销毁RobotRosApi
   RobotRosApi.get().destroy();
```

### 1、版本号

​      版本号类，见 DeviceVersion，根据type可以分主控板版本号、超宽带、电源管理板、底盘左、底盘右、超声波1、超声波2、舵机板八个版本。具体的详细情况，请查询javaDoc文档。

使用结束之后，需要销毁：

```java
   //主控板版本号查询
   DeviceVersion queryMainBroadVersion(boolean isReQuery);
   //舵机板版本号查询
   DeviceVersion queryRudderBroadVersion(boolean isReQuery);
   //其余版本号集合查询,可以根据type区分
   List<DeviceVersion> queryMountDeviceVersions(boolean isReQuery);
```

### 2、主控板状态

​      主控板状态类，见 MainBroadStatus类，详细请查阅javaDoc文档。可以通过queryMainBroadStatus()主动查询或者registerMainBroadStatusListener()被动获取。

```java
/**
 * 查询主控板状态
 *
 * @return 主控板状态
 * @see MainBroadStatus
 */
MainBroadStatus queryMainBroadStatus();

/**
 * 注册主控板状态回调
 *
 * @param mainBroadStatusListener 电池信息监听器
 */
void registerMainBroadStatusListener(@NonNull MainBroadStatusListener mbsListener);
/**
 * 反注册主控板状态回调
 *
 * @param mainBroadStatusListener 电池信息监听器
 */
void unregisterMainBroadStatusListener(@NonNull MainBroadStatusListener mbsListener);
```

### 3、电池信息

  电池信息类，包括电压、电流、电量、电池百分比，电源管理板异常信息、电机电压、电机电流。见 BatteryInfo类，详细请查阅javaDoc文档。可以通过queryBatteryInfo()主动查询或者registerBatterInfoListener()被动获取。

```java
/**
 * 查询电池信息
 *
 * @return 电池信息
 * @see BatteryInfo
 */
BatteryInfo queryBatteryInfo();

/**
 * 注册电池信息回调
 *
 * @param mBatteryInfoListener 电池信息监听器
 */
void registerBatterInfoListener(@NonNull BatteryInfoListener mBatteryInfoListener);
/**
 * 反注册电池信息回调
 *
 * @param mBatteryInfoListener 电池信息监听器
 */
void unregisterBatterInfoListener(@NonNull BatteryInfoListener mBatteryInfoListener);
```

### 4、运动信息

运动信息类，包含电机速度、里程计、本体位置和朝向等信息，见 MotionInfo类，详细请查阅javaDoc文档。可以通过queryMotionInfo()主动查询当前的运动信息。

```java
/**
 * 查询运动信息
 *
 * @return 运动信息
 * @see MotionInfo
 */
MotionInfo queryMotionInfo();
```

### 5、红外信息

红外信息类，包含红外测距值，红外解码值等信息。见InfraRedInfo类，详细请查阅javaDoc文档。可以通过queryInfraRedInfo()主动查询当前的红外信息。其中有设置和查询红外避障阈值，详细如下：

```java
/**
 * 查询红外信息
 *
 * @return 红外信息
 * @see InfraRedInfo
 */
InfraRedInfo queryInfraRedInfo();
/**
 * 查询红外避障阈值
 *
 * @return 红外避障阈值
 */
int[] queryInfraredThreshold();
/**
 * 更新红外避障阈值
 *
 * @param values 红外避障阈值
 */
boolean updateInfraredThreshold(@NonNull int[] values);
```

### 6、充电状态信息

充电的状态信息，包含：

（1）充电状态：0：非充电；1：搜索充电桩；2：到达充电桩；3：充电中；4：超时；5：无信号；

（2）充电运动调整：0：保持 1：左行 2：右行 3：直行；充电次数；放电次数。

见ChargeStatus类，详细请查阅javaDoc文档。可以通过queryChargeStatus()主动查询当前的充电状态信息。

```java
/**
 * 查询充电状态信息
 *
 * @return 充电状态
 * @see ChargeStatus
 */
ChargeStatus queryChargeStatus();
```

### 7、电源管理板信息

电源管理板信息，包含：

（1）工作模式：0：上电初始模式 1：正常断电模式  2：正常工作模式 3：延时关机模式  4：延时开机模式；

（2）开关机记录：0：无记录  1：按键触发 2：软件触发  3：定时触发  4：遥控触发。

见PowerBroadInfo类，详细请查阅javaDoc文档。可以通过queryPowerBroadInfo()主动查询当前的充电状态信息。

```java
/**
 * 查询电源管理板信息
 *
 * @return 电源管理板信息
 * @see PowerBroadInfo
 */
PowerBroadInfo queryPowerBroadInfo();
```

### 8、超声波

 （1）查询超声波值

```java
/**
 * 查询超声波值
 *
 * @return 超声波值
 */
int[] queryUltrasoundValue();
```

 （2）设置超声波扫描顺序值和查询超声波扫描序号

```java
  /**
   * 设置超声波扫描顺序值
   *
   * @param ultrasoundIndex 超声波序号 ：0 - 11
   * @param scanIndex       超声波扫描通道序号：0-5
   */
 boolean setUltrasoundScanIndex(int ultrasoundIndex, int scanIndex);

  /**
   * 查询超声波扫描序号
   *
   * @return 超声波扫描序号数组
   */
  int[] queryUltrasoundScanIndexs();
```

 （3）设置超声波避障距离和查询超声波避障距离

```java
/**
 * 设置超声波避障距离
 *
 * @param ultrasoundIndex 超声波序号：0-11
 * @param distance        0-255 盲区大小,cm为单位
 */
boolean setUltrasoundBlindAreaDistances(int ultrasoundIndex, int distance);
```

### 9、控制车轮信息

控制车轮信息，包括：运动控制字： (0x00)空档，无阻力 ，(0x01)向前行驶，(0x02)向后行驶， (0x03)速度环旋转逆时，(0x04)速度环旋转顺时， (0x05)被动刹停， (0x06)主动刹停，(0x07)位置环控制， (0x08)位置环旋转逆时，(0x09)位置环旋转顺时， (0x80)自动充电模式；轮子速度、加速度、减速度、旋转角度、位置环绝对值和驱动器控制域。

见WheelInfo类，详细请查阅javaDoc文档。可以通过queryWheelInfo()主动查询当前的控制车轮信息。

```java
/**
 * 查询主控板控制车轮信息
 *
 * @return 主控板控制车轮信息
 * @see WheelInfo
 */
WheelInfo queryWheelInfo();
```

### 10、主控板使能信息

主控板使能信息，包含自动充电使能、超声波使能、超宽带使能、左右盘驱动电机使能、安卓板通信使能、工控机通信使能和电源管理板使能。见MainBroadEnable类，详细请查阅javaDoc文档。可以通过queryMainBroadEnable()查询主控板使能信息，updateMainBroadEnable()更新主控板使能信息。

```java
/**
 * 查询主控板使能信息
 *
 * @return 主控板使能信息
 * @see MainBroadEnable
 */
MainBroadEnable queryMainBroadEnable();

/**
 * 更新主控板使能信息
 *
 * @param mainBroadEnable 主控板使能信息
 */
boolean updateMainBroadEnable(@NonNull MainBroadEnable mainBroadEnable);
```

### 11、UWB信息

UWB信息，见UWBInfo类字段，详细请查阅javaDoc文档。可以通过queryUWBInfo查询当前的UWBInfo，通过updateUWBInfo更新UWBInfo信息。

```java
/**
 * 查询UWB信息
 *
 * @return UWBInfo 实例
 * @see UWBInfo
 */
UWBInfo queryUWBInfo();
/**
 * 更新 UWBInfo
 *
 * @param uwbInfo UWBInfo实例
 */
boolean updateUWBInfo(@NonNull UWBInfo uwbInfo);
```

### 12、主控板RTC时间

查询主控板RTC时间，对应MainBroadRTC，包含有当前时间的时分秒，定时开机的时分字段。详细请查阅javaDo文档。可以通过queryMainBroadRTC()获取当前的RTC时间类，通过updateMainBroadRTC()更新。注意：SDK必须每次初始化的时候，要同步下RTC给MCU，保证MCU时间与安卓板时间一致。

```java
/**
 * 查询主控板RTC时间
 *
 * @return MainBroadRTC实例
 * @see MainBroadRTC
 */
MainBroadRTC queryMainBroadRTC();

/**
 * 更新主控板RTC时间
 *
 * @param mainBroadRTC MainBroadRTC实例
 */
boolean updateMainBroadRTC(@NonNull MainBroadRTC mainBroadRTC);
```

### 13、关闭机器人系统

​	关闭机器人系统，主控板会在30s之后，切断所有电源。在shutdownRobotSystem()返回为true的时候，安卓客户端，必须在30s之内调用关闭安卓系统接口提前关闭安卓板。见【安卓系统新增API】

```java
/**
 * 关闭机器人系统
 * 主控板会延迟60s后切断所有的电源。
 *
 * @return true 表示关闭成功，false表示关闭失败
 */
boolean shutdownRobotSystem();
```



### 14、重启机器人系统

​	关闭机器人系统，主控板会在30s之后，切断所有电源。在restartRobotSystem()返回为true的时候，安卓客户端，必须在30s之内调用关闭安卓系统接口提前关闭安卓板。见【安卓系统新增API】

```java
/**
 * 重启机器人系统
 * 主控板会延迟30s后切断所有的电源。
 *
 * @return true 表示重启成功，false表示重启失败
 */
boolean restartRobotSystem();
```



### 15、呼吸灯

四代客服呼吸灯改为双耳上，可以随意RGB值控制灯光颜色，如下：

```java
/**
 * LED呼吸灯开关
 *
 * @param onOff true 表示打开，false表示关闭
 */
boolean ledSetOnOff(boolean onOff);

 /**
  * LED呼吸灯设置RGB值
  *
  * @param r red值，(0-255)
  * @param g green值，(0-255)
  * @param b blue值，(0-255)
  */
 boolean ledSetColor(int r, int g, int b);
```

### 16、头部信息和运动

获取头部信息，需要根据queryHeadInfo()主动获取，见类HeadInfo，包含头部当前的角度、电机电流及其各种状态，详细见javaDoc文档。头部运动调用turnhead()，具体见如下：

```java
/**
 * 查询舵机板的头部信息
 *
 * @return 头部信息
 * @see HeadInfo
 */
HeadInfo queryHeadInfo();

/**
 * 头部运动,不能及时改变角度和方向,在转动过程中,调用改方法是不起效果的.
 *
 * @param speed 默认速度5 r/min,取值范围（0-15）
 * @param angle 头部转到的角度（0-180，正前方为90度）
 */
boolean turnHead(int speed, int angle);

/**
* 头部转到指定角度,角度跟踪模式,用于运动过程中及时改变转动角度和速度.
* angle 头部转到的角度（0-180度，正前方为90度）
* @since SDK 1.0.6
*/
boolean turnHeadTracking(int speed,int angle);
```

### 17、手臂信息和运动

获取手臂信息，需要根据queryArmInfo()主动获取，见类ArmInfo，包含手臂当前的角度、运动速度及其各种状态，详细见javaDoc文档。左臂运动调用turnLeftArm()，右臂运动调用turnRghtArm()。若需要双臂同步运动，先要syncBothArms()设置双臂同步模式，再调用左臂turnLeftArm()运动。

```java
/**
 * 查询舵机板的手臂信息
 *
 * @param type 手臂类型：左臂或者右臂
 * @return 手臂信息
 * @see ArmInfo
 */
ArmInfo queryArmInfo(int type);

/**
 * 左臂运动
 *
 * @param speed 默认速度 10 r/min,取值范围（0-10）
 * @param angle 手臂转动到的角度（120-360，垂直地面方向180度）
 */
boolean turnLeftArm(int speed, int angle);
/**
 * 右臂转动
 *
 * @param speed 默认速度 10 r/min,取值范围（0-10）
 * @param angle 手臂转动到的角度（120-360，垂直地面方向180度）
 */
boolean turnRightArm(int speed, int angle);
/**
 * 双臂同步
 *
 * @param armSyncMode 同步默认
 */
boolean syncBothArms(@SyncArmMode int armSyncMode);
```

### 18、舵机板状态信息

舵机板信息，对应RudderStatus类，包含舵机板各个信息，详细请查阅javaDoc文档。可以用queryRudderStatus()查询舵机板状态信息，也可以注册监听器，被动获取。详细方法如下:

```java
/**
 * 查询舵机板状态信息
 *
 * @return 舵机板状态信息
 * @see RudderStatus
 */
RudderStatus queryRudderStatus();

/**
 * 注册舵机板状态回调
 *
 * @param rudderStatusListener 舵机板监听器
 */
boolean registerRudderStatusListener(@NonNull RudderStatusListener rudderStatusListener);

/**
 * 反注册舵机板状态回调
 *
 * @param rudderStatusListener 舵机板监听器
 */
boolean unregisterRudderStatusListener(@NonNull RudderStatusListener rudderStatusListener);
```

### 19、风扇和温度传感器

​	舵机板上有温度传感器接口，可以读取当前温度传感器的值，设置和读取风扇的启动的阈值。

```java
/**
 * 设置风扇温度阈值
 *
 * @param temp 风扇温度阈值
 */
boolean fanSetTempThreshold(int temp);

/**
 * 读取风扇温度阈值
 *
 * @return 风扇温度阈值
 */
boolean fanGetTempThreshold();

/**
 * 读取温度传感器的温度
 *
 * @return 传感器的温度
 */
boolean getCurrentSensorTemp();
```

### 20、MCU升级

mcu升级，需要先指定升级的类型，详细见McuBinType类，类型有：左轮电机驱动板、右轮电机驱动板、

电源管理板、超声波板1、超声波板2、主控板、舵机板。升级过程中出现错误会返回错误码，具体错误码见McuUpdateErrorCode类。更加详细的说明请查阅javaDoc文档。

！！！特别注意：升级过程中不能调用RobotRosApi的任何接口。

```java
/**
 * 升级主控板相关bin
 *
 * @param binType           bin文件类型
 * @param binPath           bin文件的路径地址
 * @param mcuUpdateListener mcu升级监听器
 * @see com.szyh.iwaasdk.sdk.ros.define.RosDefine.McuBinType
 */
void updateMcuByBinType(@McuBinType int binType, @NonNull String binPath, @NonNull McuUpdateListener mcuUpdateListener);
```

### 21、表情屏板版本号

```java
/**
 * 查询表情屏版本号
 *
 * @return 表情屏版本号
 */
String queryExpressionScreenVersion();
```
### 22、表情屏切换表情

```java
/**
 * 切换表情屏表情
 *
 * @param expressionIndex 表情ID 取值范围[0,9]
 *                        第一组表情：说话
 *                        第二组表情：眨眼
 *                        第三组表情：调皮
 *                        第四组表情：爱心
 *                        第五组表情：思考
 *                        第六组表情：大笑
 *                        第七组表情：奋斗
 *                        第八组表情：小心眼
 *                        第九组表情：充电
 *                        第十组表情：导航
 */
void changeExpression(int expressionIndex);
```
### 23、表情屏查询当前表情的ID

```java
/**
 * 查询当前表情的ID
 *
 * @return 当前表情的ID
 */
int queryExpressionIndex();
```
### 24、低电量报警电量百分比

```java
/**
 * 设置低电量报警的百分比值。
 *
 * @param percent 百分比值（0--100）低于这个值时候，会强制关机。
 */
boolean setLowBatteryAlarmPercent(int percent);

/**
 * 获取低电量报警的百分比值
 *
 * @return 百分比值（0--100）低于这个值时候，会强制关机。
 */
int getLowBatteryAlarmPercent();
```

### 25、写入配置信息确认

```java
/**
 *  写入配置信息确认。
 * ！！！特别注意！！！
 * RobotRosApi调用这个一下方法后，
 *    updateMainBroadEnable( ? );
 *    setUltrasoundScanIndex( ? );
 *    setUltrasoundBlindAreaDistances( ? );
 *    setLowBatteryAlarmPercent( ? );
 *    updateInfraredThreshold（?）;
 * 必须需要调用该方法，否则无法修改。确认后，主控板在1秒之内完成重启。
 */
boolean writeConfigConfirm();
```

### 26、手臂电机参数

```java
  /**
     * 参数保存到FLASH标志。
     *
     * @return true表示写入成功，false表示写入失败
     */
    boolean saveParaToRudderBroad();

    /**
     * 更新手臂电机参数，更新成功之后需要调用saveParaToRudderBroad() 参数保存到FLASH。
     *
     * @param armType 电机类型 详细见ArmInfo LEFT 和 RIGHT
     * @param armPara 手臂电机参数，长度3，依次是电机比例项、电机积分项和电机加减速度；
     *                电机比例项【范围：40--200】；
     *                电机积分项【范围：1-50】；
     * @return true表示更新成功，false表示更新失败。
     */
    boolean updateArmPara(int armType, int[] armPara);

    /**
     * 查询手臂电机参数。
     *
     * @param armType 电机类型 详细见ArmInfo LEFT 和 RIGHT；
     * @return 手臂电机参数，长度3，依次是电机比例项【范围：40--200】、
     *         电机积分项【范围：1-50】和电机加减速度【范围：0-100】；
     */
    int[] queryArmPara(int armType);
```

