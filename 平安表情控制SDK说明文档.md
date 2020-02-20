### 平安表情控制SDK说明

​		该SDK是用于平安机器人控制表情屏动画的功能，文件名称：PingAnEmotionSDK-release-1.0.aar。

### 一、连接服务

​	建议在Applicaiton子类中做操作。

```java
/**
* true表示有重连机制。
*/
PAEmotionApi.getInstance().connectPAEmotionService(true, new ConnectEmotionCallback() {
            @Override
            public void onConnectEmotionOpen() {
                
            }

            @Override
            public void onConnectEmotionClose(int code, String reason, boolean remote) {
                
            }

            @Override
            public void onConnectEmotionError(Exception e) {
               
            }
        });
```



### 二、断开服务

​	App退出前必须要断开服务。代码如下。

```java
PAEmotionApi.getInstance().disconnectPAEmotionService();
```



### 三、切换表情动画

​	切换动画操作。默认有：blink,sleep,smile,xixi。

​	如有要 新增，在sdcard目录：**/pingan/appData/emotionnode/web/images/**，新增gif动画图片。

```java
/**
* String json 格式：
	{"command":[{"commandCode":"changeEmotion","commandValue":表情gif名称}]}
*	如需要显示 sleep.gif动画，则发送消息包的commandValue为"sleep"
*/
PAEmotionApi.getInstance().sendMessage(String json);
```

