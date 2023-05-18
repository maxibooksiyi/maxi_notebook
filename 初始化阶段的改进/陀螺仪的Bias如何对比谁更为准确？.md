陀螺仪的Bias如何对比谁更为准确？

这里有

所以它陀螺仪的偏置真值如何得到的？
![输入图片说明](https://foruda.gitee.com/images/1684345155994052933/fadeb83a_8668676.png "屏幕截图")

euroc官方似乎是有给IMU标定出的陀螺仪的bias的
![输入图片说明](https://foruda.gitee.com/images/1684345875299324193/006e7edb_8668676.png "屏幕截图")
vins里的配置文件似乎也是有填写陀螺仪的偏置的？
![输入图片说明](https://foruda.gitee.com/images/1684345970649987406/4fdc9df9_8668676.png "屏幕截图")

两者的差就是陀螺仪的偏置，那么视觉旋转越准确，陀螺仪偏置的估计自然就越准确了。
https://zhuanlan.zhihu.com/p/145932714
![输入图片说明](https://foruda.gitee.com/images/1684346078452962003/7ea974ac_8668676.png "屏幕截图")

贺一家说他们的这个准是因为求的旋转准，所以估计的陀螺仪的bias就准，确实是这样的。
![输入图片说明](https://foruda.gitee.com/images/1684350096542451372/d4b0df82_8668676.png "屏幕截图")


陀螺仪的偏置确实是可以标定出来的

相当于每次运行都对IMU进行一次标定！！！IMU每次使用前都进行一次校准。
![输入图片说明](https://foruda.gitee.com/images/1684350322046498855/6e76361e_8668676.png "屏幕截图")
https://blog.csdn.net/weixin_40224537/article/details/106179944
![输入图片说明](https://foruda.gitee.com/images/1684350377448733220/fad13e25_8668676.png "屏幕截图")


 3:09:12
自己打印一下vins优化出的陀螺仪偏置，看看是不是实际误差那么小

 3:09:42
看看是不是跟那个官方提供的偏置比的


其实vins的终端有打印估计出的陀螺仪的零偏！！！！打印三个值应该是欧拉角吧？单位是度还是弧度？
![输入图片说明](https://foruda.gitee.com/images/1684378049558867097/2e0c2e60_8668676.png "屏幕截图")
https://zhuanlan.zhihu.com/p/465689538
![输入图片说明](https://foruda.gitee.com/images/1684378555275445889/c9a60596_8668676.png "屏幕截图")
https://blog.csdn.net/qq_41883714/article/details/111665537
.transpose()是使用转置矩阵的意思
![输入图片说明](https://foruda.gitee.com/images/1684378654581833030/f915b133_8668676.png "屏幕截图")

那剩下就是如何和euroc的官方的零偏进行比对了？

https://blog.csdn.net/qq_43526137/article/details/127486111
![输入图片说明](https://foruda.gitee.com/images/1684380423620772198/13dbced9_8668676.png "屏幕截图")
我对了下那这个三个就是euroc给出的陀螺仪的bias了，单位是弧度/s  对陀螺仪给的角速度！！！
![输入图片说明](https://foruda.gitee.com/images/1684380534480007856/ed42cfc0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1684380520117648329/4286ef16_8668676.png "屏幕截图")
euroc给的陀螺仪偏置基本短时间内都是一个固定值
这数量级和vins估计出的差不多，那vins也应该是这个单位！！！！！剩下的就是如何计算对比了！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1684380603388049653/a8d2e0ff_8668676.png "屏幕截图")

vins确实是把初始化的一些结果都在终端打印出来了
跑单目IMU的情况最后也会有一个
![输入图片说明](https://foruda.gitee.com/images/1684380972559100198/10338e0e_8668676.png "屏幕截图")


还有你需要把实际这个视觉和IMU旋转对齐的公式完全弄清楚，怎么计算的弄清楚，这样才能很好替换。

最简单的方式就是三个方向的角速度的偏差百分比直接线性相加，得到总的误差百分比。确实你其中一个大了总的也会变大。其中一个小了总的也会变小，而且三个方向是解耦的，我觉得这么算是可以的。
或者是已知和三个坐标轴的角度，求总的角度值，这个应该有公式吧。用这个公式算吧。

![输入图片说明](https://foruda.gitee.com/images/1684381798251272833/f831aed9_8668676.png "屏幕截图")

所用的每帧之间的相对旋转，是在全局优化后的，所以这个全局优化谁优化的位姿更好，那么自然，陀螺仪零偏就更准了！！！从这个维度可以证明优化加入结构矩形面重投影约束的有效性。
陀螺仪零偏估计的完整过程在这
https://zhuanlan.zhihu.com/p/465689538
![输入图片说明](https://foruda.gitee.com/images/1684382169126271893/75518518_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1684382491873537948/4bc267ec_8668676.png "屏幕截图")