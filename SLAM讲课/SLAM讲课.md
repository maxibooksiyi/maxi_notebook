讲课自己录视频，提供PPT和题，视频30分钟-1个小时就可以了。是出课程。

SLAM未来是在具体场景下的提升优化（上海交大邹丹平）

带看一下各种SLAM的视频，点线SLAM，语义SLAM 视觉激光SLAM

前端，特征点法，直接法

卡尔曼，优化

vins可以理解为  opencv+ceres，也就是前端+后端，前端给后端提供优化初值，多视图几何+非线性优化


初始化讲解啊，前端原理讲解，后端讲解，公式推导。

![输入图片说明](https://foruda.gitee.com/images/1663208710023260236/d1771de2_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1663209589386206804/a1a252ca_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663209578796916904/24fc9302_8668676.png "屏幕截图")


SLAM另一个是建图（我想起来了是，盐粒讲的）
![输入图片说明](https://foruda.gitee.com/images/1663209922508691418/a0dfb9a7_8668676.png "屏幕截图")


能把SLAM的一些基础逻辑讲清楚透彻就很不错，不是死记硬背的那种

比如初始化真正的作用。能够讲到VINS=opencv+ceres这个层面。


弄出一个思维导图

自己手写VIO没有那么难。



给看视频的SLAM
vins  LVI-SAM FAST-LIO


把前端，后端的基础原理讲清楚，多视图几何讲清楚。ceres的原理讲清楚。

SLAM
我把视觉SLAM理解为你多视图几何+非线性优化是对的
![输入图片说明](https://foruda.gitee.com/images/1663236880411816636/52aed152_8668676.png "屏幕截图")


FAST-LIO2改进在哪里
https://blog.csdn.net/xhtchina/article/details/125916811
![输入图片说明](https://foruda.gitee.com/images/1663240839585796577/ce048345_8668676.png "屏幕截图")


注意优化的路标点的逆深度，不是路标点位姿。
![输入图片说明](https://foruda.gitee.com/images/1663241878474338254/042dec82_8668676.png "屏幕截图")


vins前端给后端发的东西
![输入图片说明](https://foruda.gitee.com/images/1663245249444746391/882a8c3e_8668676.png "屏幕截图")
看来vins前端没有直接算出位姿啊，前端似乎只是跟踪特征点用的，初始化看来还真的就是给优化初始值了的！！！！！！！位姿值都是来自于后端滑窗优化出来的了。那这么来看，整个核心都是在后端了，在那个estimate了，前端只是做tarck的。连初值都不提供了。
之前也是有过疑问，初始化完成后，每新来一帧，怎么算的，就算是优化也有个初始位姿吧，是不是就是PNP得到的？PNP得到后进而再优化？
![输入图片说明](https://foruda.gitee.com/images/1663245145684127732/05b9b750_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663245526156835565/49061fb8_8668676.png "屏幕截图")

那些2D-2D 2D-3D 3D-3D是在特征点已经匹配的基础之上，特征点匹配,vins是用光流去跟踪匹配的。
![输入图片说明](https://foruda.gitee.com/images/1663246475395695610/d2698c28_8668676.png "屏幕截图")

三角化就是已知相机运动，求特征点3D位置，2D-2D 2D-3D 3D-3D是求解相机位姿的不是特征点位姿的，三角化是求特征点位置了，所以区分开来，这样分得清楚了吧。
![输入图片说明](https://foruda.gitee.com/images/1663246614937909173/1c67ecd5_8668676.png "屏幕截图")
https://blog.csdn.net/jdy_lyy/article/details/119258236
![输入图片说明](https://foruda.gitee.com/images/1663247160673851784/e5cedf3d_8668676.png "屏幕截图")
现在再看高翔PPT的目录有感觉了把，为什么第一个是特征点匹配，然后2D-2D 2D-3D 3D-3D 最后是三角化
![输入图片说明](https://foruda.gitee.com/images/1663248022837334176/b2e255ec_8668676.png "屏幕截图")

那么现在再去理解2D-3D的PNP应该是这个意思，一直一个相机位姿，那么这个相机投影平面上的2D特征投影点，就相当于知道3D位置了，这个时候如果在知道这个对应特征点在另一个相机中的投影位置（2D），就可以算出那个相机的位姿了。和我们理解的二维码的那种PNP可能还有点不一样，当然本质原理一样。

 22:35:54
有一个各种SLAM前端方法的图，可以找出来

 22:37:56
分为特征提取，特征匹配

ORB属于特征提取，光流属于特征匹配方法，不冲突
https://blog.csdn.net/weixin_41245988/article/details/115857142
![输入图片说明](https://foruda.gitee.com/images/1663252722566587484/c26c8ae5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663253217149765078/5004d26f_8668676.png "屏幕截图")
一种是通过描述子去匹配，一种是通过光流去匹配。
![输入图片说明](https://foruda.gitee.com/images/1663254955826805724/6bd164d8_8668676.png "屏幕截图")
可以看到很多都是用光流去跟踪特征点，vins不是个例
https://mp.weixin.qq.com/s/EPS1T-DLEndxYUFCFFzmdA
![输入图片说明](https://foruda.gitee.com/images/1663252940794133149/9153e4f2_8668676.png "屏幕截图")
https://blog.csdn.net/qq_41861406/article/details/123833979
![输入图片说明](https://foruda.gitee.com/images/1663254450592227010/532a25bc_8668676.png "屏幕截图")
崔华坤的vins文档讲前端的时候也就是特征点检测+特征点跟踪
![输入图片说明](https://foruda.gitee.com/images/1663256249557079023/1710a15e_8668676.png "屏幕截图")

这个图可以再好好理解一下
![输入图片说明](https://foruda.gitee.com/images/1663246744333989652/95c2ecdc_8668676.png "屏幕截图")


真正讲一次课确实可以看到需要自己的还没有理解清楚的地方。
到底初始化完成后，每帧位姿怎么估计的
![输入图片说明](https://foruda.gitee.com/images/1663257142021860632/a8b2873a_8668676.png "屏幕截图")

回环优化具体残差优化过程是什么样的。你还讲不清楚的。

还是高翔跟我讲清楚了光流法和特征匹配的关系，用光流法就不需要计算描述子匹配了。光流法属于基于特征点的前端
![输入图片说明](https://foruda.gitee.com/images/1663269913828318943/4b57ef02_8668676.png "屏幕截图")


vins fusion gpu的残差项分析
https://blog.csdn.net/xiaojinger_123/article/details/123176942
![输入图片说明](https://foruda.gitee.com/images/1663272686546852568/308d5b16_8668676.png "屏幕截图")
两个约束即两个残差项，分别是：vio factor以及gps factor，对于vio factor，观测值由vio的结果提供，对于gps factor，观测值由Gps数据的结果提供。
我似乎明白了，对于这两个残差项的估计值那就是实际的估计值！！！！！！！！！！！！！！！！！！！！！观测值就是各自的观测值！！！！！！！！！！！！！！是不是构建IMU残差项的时候也是这个思路！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！这是否也可以作为多传感器融合的一个基本思路。