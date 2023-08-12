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