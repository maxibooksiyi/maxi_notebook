我感觉可以在这个RTPL-VIO的基础上改为MLSD的
https://gitee.com/maxibooksiyi/Real-Time-PL-VIO
![输入图片说明](https://foruda.gitee.com/images/1691802623785430938/4d14b968_8668676.png "屏幕截图")

这个我看我也是跑过的，是OK的。应该是基于eurocbag包跑的，因为里面我还没有加D435i的config文件。
![输入图片说明](https://foruda.gitee.com/images/1691802753811716228/440a1519_8668676.png "屏幕截图")

今天再跑了下确实是OK的。实时性也OK。
![输入图片说明](https://foruda.gitee.com/images/1691804548122221158/da5f3fbd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691804608204212379/c1751878_8668676.png "屏幕截图")

把MLSD加上之后播放bag包跑，可能bag包播放太快，但是MLSD速度检测额没有那么快，所以...我看看把bag包播放速度变慢是否好一些？
![输入图片说明](https://foruda.gitee.com/images/1691806888022670118/54bb14d3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691806894165808813/0b639bad_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691806875124635374/f0cfcccd_8668676.png "屏幕截图")


太慢了跑不起来，二分之一的速度播放能跑起来，但是这结构也不好，估计还是MLSD延时太大了，怪不得有的选择读取bag包的方式。
![输入图片说明](https://foruda.gitee.com/images/1691807353114461431/757e33ac_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691807340436332594/93ba3fb1_8668676.png "屏幕截图")

估计主要靠点特征跑完的，线特征跟不上应该。


bag包改为0.1倍速播放
![输入图片说明](https://foruda.gitee.com/images/1691817739729941763/7c8c3341_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1691817769589795641/e38f65ca_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691817916617259101/32444dc0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691817932073822351/e17bd75d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691818052734752726/f368d3cd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691818160592936693/723675c2_8668676.png "屏幕截图")
这是最终跑完，虽然位姿没有回到起点，但是一个是最开始一段有点漂移后面基本都是OK的，从建图效果可以看出来。从建图中也可以看出是最开始起飞那一阵子有一点漂移，后面应该都OK。之前尝试0.1倍速播放以为不行是我等待的时间不够长，它bag包前面几秒钟在初始化应该，所以没有东西输出的，0.1倍速要等将近一分钟，多等下就有输出了，就可以正常跑了所以不用弄成读取bag包的形式也是可以的。目前看0.1倍速MLSD是跟得上的，除了最开始有点小漂移外，其他的定位建图基本都挺OK的。
![输入图片说明](https://foruda.gitee.com/images/1691818494572998065/72e48249_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691818543021638368/2aa86b83_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691818751276794336/5e0ce8a9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691818766828096408/d2ae5987_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691818787950383560/52bf8499_8668676.png "屏幕截图")
算是初步在线跑起来了吧。