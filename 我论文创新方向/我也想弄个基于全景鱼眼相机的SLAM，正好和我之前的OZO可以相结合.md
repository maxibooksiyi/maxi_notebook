我也想弄个基于全景鱼眼相机的SLAM，正好和我之前的OZO可以相结合，我觉得这也是很有意义的改进方向，不是在凑数。

也算是一种回归，也向我之前的工作致意

https://mp.weixin.qq.com/s/43Hyk76FH_OYXHWXtjzW9w
![输入图片说明](https://foruda.gitee.com/images/1661658458909006382/92c3d1a0_8668676.png "屏幕截图")


vins-fisheye算是一个，我要把vins-fisheye跑起来。

之前看到牛津大学也弄了
![输入图片说明](https://foruda.gitee.com/images/1661658560579039005/0b8573ac_8668676.png "屏幕截图")


在vins上用鱼眼相机是不是都不用改相机模型？都是MEI模型？

https://blog.csdn.net/weixin_45810108/article/details/116917579
![输入图片说明](https://foruda.gitee.com/images/1661660692396140934/42d7a465_8668676.png "屏幕截图")

https://www.freesion.com/article/6812232318/
![输入图片说明](https://foruda.gitee.com/images/1661660761290033465/fab1084a_8668676.png "屏幕截图")


我现在跑Vins还是用的针孔相机模型，可以看看代码里面到底支持几种相机模型
![输入图片说明](https://foruda.gitee.com/images/1661662272874404427/a2759e6e_8668676.png "屏幕截图")