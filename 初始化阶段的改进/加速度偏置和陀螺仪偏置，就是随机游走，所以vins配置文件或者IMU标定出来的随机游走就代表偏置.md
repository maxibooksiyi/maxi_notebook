加速度偏置和陀螺仪偏置，就是随机游走，所以vins配置文件或者IU标定出来的随机游走就代表偏置
![输入图片说明](https://foruda.gitee.com/images/1684418106287339267/a0387e0d_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1684447164503259653/5caab885_8668676.png "屏幕截图")

三个方向的偏置和总偏置，这是当初自己进行IMU标定得出的。
![输入图片说明](https://foruda.gitee.com/images/1684418294415199679/9ddc8bd1_8668676.png "屏幕截图")

我发现规律了，总的陀螺仪的偏置其实就是三个方向偏置的平均。那这样我知道怎么去算了。
![输入图片说明](https://foruda.gitee.com/images/1684418447765729060/3e6eff3f_8668676.png "屏幕截图")

https://blog.csdn.net/qq_35616298/article/details/116190164
![输入图片说明](https://foruda.gitee.com/images/1684424405132158832/d957261b_8668676.png "屏幕截图")