## **1.开发环境**

### 1. 环境要求

- 1.[NetCore2.2以上](https://dotnet.microsoft.com/download/dotnet-core/2.2)
- 2.[Mono](https://www.mono-project.com/download/stable/)
- 3.[GitForWindows](https://gitforwindows.org/)(Windows用户才需要)

### 2. 目录安排
![Screen Shot 2019-11-15 at 10.14.28 AM.png](https://upload-images.jianshu.io/upload_images/11593954-512d44c85f835292.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 1.Game.Model
    - 这里放置的是MVC 中Model and Control 代码（Logic 层）
- 2.Game.View
    - 这里放置的是MVC 中View 代码（View 层），依赖于Model  层
- 3.Tools.UnsafeECS.ECSDefine.Game 
    - 这里放置的是你对游戏中 Entity  Component  System 以及全局状态 State 的定义,必须保证该子dll  是能编译的（不能依赖于Model 或 View 层）
- 4.Scripts
    - 这里放置一些Editor或和游戏逻辑无关的代码

### 3. Tools.UnsafeECS.ECSDefine 定义详解

#### 0. 代码生成

1. Windows 用户
    - 使用gitBash 执行 Client.Unity/DataAndTools/Tools/UpdateAndCodeGen_Win.sh
    
2. Mac 用户
    - 使用命令行执行 Client.Unity/DataAndTools/Tools/UpdateAndCodeGen.sh
    - 或直接双击运行 Client.Unity/DataAndTools/Tools/UpdateAndCodeGen  (注意无后缀)


## **2.如何运行**

### **1.单机模式**
 - 1.打开场景
![Screen Shot 2019-11-13 at 4.48.20 PM.png](https://upload-images.jianshu.io/upload_images/11593954-fb2066c0652e5cd0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 2. 确保钩上了 ClientMode  选项
![Screen Shot 2019-11-13 at 4.49.50 PM.png](https://upload-images.jianshu.io/upload_images/11593954-5dafa8d3640934b2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 3. 运行 游戏
    - A  D  控制方向
    - Space  释放技能 (Boid demo 才有技能)

### **2.联网模式**
- 1.打开Game.sln 
![Screen Shot 2019-11-13 at 4.59.36 PM.png](https://upload-images.jianshu.io/upload_images/11593954-b4990f7daa51223e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 2.编译并运行 Game.sln
![[图片上传中...(Screen Shot 2019-11-13 at 4.50.45 PM.png-75d531-1573782602414-0)]
](https://upload-images.jianshu.io/upload_images/11593954-33601348642f30af.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


- 3.确保关闭了单机模式  ClientMode
![Screen Shot 2019-11-13 at 4.50.45 PM.png](https://upload-images.jianshu.io/upload_images/11593954-0dbb32d16f646c97.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 4.Build 
![Screen Shot 2019-11-13 at 5.03.04 PM.png](https://upload-images.jianshu.io/upload_images/11593954-c97d439635944ffc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 5.Run Client
![Screen Shot 2019-11-13 at 5.07.33 PM.png](https://upload-images.jianshu.io/upload_images/11593954-7f73394ad639eadf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 6. 现在是简单帧同步模式 

![Screen Shot 2019-11-13 at 5.09.51 PM.png](https://upload-images.jianshu.io/upload_images/11593954-dbc45db61ba001d9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


（Build 版本代码中为了方便测试，做了限制自动绕圈圈，你可以修改他）
![Screen Shot 2019-11-15 at 10.04.02 AM.png](https://upload-images.jianshu.io/upload_images/11593954-30209b83a9618d66.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)