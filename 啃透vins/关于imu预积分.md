
https://zhuanlan.zhihu.com/p/534577566

![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/185123_06ab21f9_8668676.png "屏幕截图.png")


![](https://images.gitee.com/uploads/images/2022/0731/185001_c42ba070_8668676.png "屏幕截图.png")


IMU预积分的本质就是把优化时不变的量提取出来，减少计算量
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/202009_234ec1d9_8668676.png "屏幕截图.png")

https://zhuanlan.zhihu.com/p/496251065
![输入图片说明](https://images.gitee.com/uploads/images/2022/0731/202323_ad896d71_8668676.png "屏幕截图.png")


结合这两篇来看就可以理得比较清晰了，比崔华坤的写得好多了
https://zhuanlan.zhihu.com/p/496251065
https://blog.csdn.net/walking_roll/article/details/119517861


计算误差传递是为了计算IMU残差项对应的信息矩阵也就是协方差。也就相当于权重。


IMU的残差到底指什么跟什么的差？