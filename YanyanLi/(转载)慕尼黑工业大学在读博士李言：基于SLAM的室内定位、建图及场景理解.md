
https://zhidx.com/p/337987.html
![输入图片说明](https://foruda.gitee.com/images/1660924243309489947/屏幕截图.png "屏幕截图.png")

https://course.zhidx.com/c/N2U1OTcyMzg4NTM2ZDg1Mjg1MTM=
![输入图片说明](https://foruda.gitee.com/images/1660924506530654669/屏幕截图.png "屏幕截图.png")

需要手机微信登录，还是可以看的
https://apposcmf8kb5033.pc.xiaoe-tech.com/live_pc/l_62cd3d9ae4b050af239ae80f
![输入图片说明](https://foruda.gitee.com/images/1660924632856695909/屏幕截图.png "屏幕截图.png")

李言侧重于室内SLAM，室内SLAM和通用SLAM还是有些区别的。

![输入图片说明](https://foruda.gitee.com/images/1660924990038159134/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1660925126042896570/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1660962130885326100/屏幕截图.png "屏幕截图.png")


deeplearning和SLAM结合的时候永远需要考虑一个问题，你怎么去相信你网络得出的结果。
![输入图片说明](https://foruda.gitee.com/images/1661051122299193090/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1661051436180396687/屏幕截图.png "屏幕截图.png")
如果没有好的结构就退化成单纯的点线面SLAM，有的话就结合曼哈顿，亚特兰大。
![输入图片说明](https://foruda.gitee.com/images/1661051627215322758/屏幕截图.png "屏幕截图.png")

盐粒今年的论文，他希望做出一个像ORBSLAM VINS的一个独立开来的indoor SLAM,也想开源
![输入图片说明](https://foruda.gitee.com/images/1661052726844862107/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661053170598986473/屏幕截图.png "屏幕截图.png")


只要用到这种深度学习的话你就不能全信他，你得决定哪里可信哪里不可信。

![输入图片说明](https://foruda.gitee.com/images/1661053816908765913/屏幕截图.png "屏幕截图.png")

初值好的时候才能用高斯牛顿
这块讲了LM和高斯牛顿的区别
他在后端优化这里也是有改进的
![输入图片说明](https://foruda.gitee.com/images/1661054139028370490/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661054375984108863/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661055440143214093/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661055656139324763/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661055792381131586/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661055885328838498/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661056022670815838/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661056064210435768/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661056225305591492/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661056234349570484/屏幕截图.png "屏幕截图.png")


SLAM是有两个重心的，定位是一个重心，建图是一个重心。 ORBSLAM VINS SVO ...这些以位姿估计为核心，建图就顺带建个图，基本是机器人也没办法用。以kinect fusion  bundle fusion 等这一大堆fusion的工作他们是以建图为核心，然后顺带把pose做出来了，它不是通过优化重投影误差来得到pose，它是建图建得好的话我的pose就很好。所以这是两个核心。

盐粒说的侧重建图的应该指这个
![输入图片说明](https://foruda.gitee.com/images/1661056977400184498/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1661057001363219106/屏幕截图.png "屏幕截图.png")

盐粒这里做了一个双中心的SLAM
![输入图片说明](https://foruda.gitee.com/images/1661057092768953220/屏幕截图.png "屏幕截图.png")


似乎SVO说到了很多次，似乎和ORBSLAM VINS快并列的这么一个SLAM了。
贺一家也在SVO上做过优化加入了edge对吧。
甚至还有pl-svo
![输入图片说明](https://foruda.gitee.com/images/1661060416949054021/屏幕截图.png "屏幕截图.png")

ORBSLAM相对于vins也好，相对于SVO也好，它能给你一个非常全貌的一个东西，而且它整理得非常非常清楚，它的逻辑非常非常清楚，这么复杂的架构下逻辑又非常非常清楚。入门SLAM可以去读读ORBSLAM的代码。


看了这个视频之后再去看盐粒的《SLAM中的几何与学习方法》这本书，里面很多概念就很熟悉了，很多其实在介绍他自己的一些工作，像优化方法BFGS啊，struct SLAM等等的