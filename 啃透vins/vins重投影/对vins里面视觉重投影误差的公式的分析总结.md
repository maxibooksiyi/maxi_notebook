
从零手写VIO里面对重投影误差的写法
这个看得还是很好理解的
![输入图片说明](https://foruda.gitee.com/images/1661270403995994842/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1661270070538369634/屏幕截图.png "屏幕截图.png")

3D视觉工坊的vins-fusion课程里面的重投影误差也就这个公式啊，后面还基于这个公式去算雅可比了的。在 视觉惯性里程计（中）那节
![输入图片说明](https://foruda.gitee.com/images/1661273178424495026/屏幕截图.png "屏幕截图.png")

这里也是的
https://zhuanlan.zhihu.com/p/492125536
![输入图片说明](https://foruda.gitee.com/images/1661522537650768854/d92dd16c_8668676.png "屏幕截图")

这个和vins的对比起来看是否就好理解一些了。

这里除一下是否就是转为归一化坐标系了？但是解释里面已经说分子是归一化坐标了啊。
![输入图片说明](https://foruda.gitee.com/images/1661270609129960149/屏幕截图.png "屏幕截图.png")

https://blog.csdn.net/longjing1113/article/details/8199941
![输入图片说明](https://foruda.gitee.com/images/1661271417401836731/屏幕截图.png "屏幕截图.png")

https://zhidao.baidu.com/question/149406639.html
![输入图片说明](https://foruda.gitee.com/images/1661271467558055472/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661271510876201898/屏幕截图.png "屏幕截图.png")


除了之后才代表那个向量箭头
https://zhuanlan.zhihu.com/p/267993171
![输入图片说明](https://foruda.gitee.com/images/1661272081858700797/屏幕截图.png "屏幕截图.png")

这种双竖杠的还不少
https://zhuanlan.zhihu.com/p/267993171
![输入图片说明](https://foruda.gitee.com/images/1661272268440197519/屏幕截图.png "屏幕截图.png")


vins-mono论文里面这块有专门讲解说明的，论文里面说得也挺细的
![输入图片说明](https://foruda.gitee.com/images/1661273576935816732/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1661273689129722801/屏幕截图.png "屏幕截图.png")

这里或许可以解答我的疑惑
标准正交基？
https://www.cnblogs.com/glxin/p/11990551.html
![输入图片说明](https://foruda.gitee.com/images/1661274215249132139/屏幕截图.png "屏幕截图.png")


![输入图片说明](https://foruda.gitee.com/images/1661274410580959194/屏幕截图.png "屏幕截图.png")

似乎就是为了找到标准正交基用的
https://www.cnblogs.com/glxin/p/11990551.html
![输入图片说明](https://foruda.gitee.com/images/1661274919121035028/屏幕截图.png "屏幕截图.png")

https://www.cnblogs.com/glxin/p/11990551.html
![输入图片说明](https://foruda.gitee.com/images/1661442956652865995/33f1be42_8668676.png "屏幕截图")
之所以在定义残差用单位球平面，因为这种方式适合所有摄像头。
https://blog.csdn.net/weixin_37835423/article/details/111084263
![输入图片说明](https://foruda.gitee.com/images/1661442449368593769/4551532e_8668676.png "屏幕截图")

vins-mono论文里面作者自己也这么说
https://www.bilibili.com/read/cv14123709/
![输入图片说明](https://foruda.gitee.com/images/1661442917947580945/cfc98f91_8668676.png "屏幕截图")


https://blog.csdn.net/YuYunTan/article/details/84134965
![输入图片说明](https://foruda.gitee.com/images/1661444191177799083/1d5ac982_8668676.png "屏幕截图")


红框这个我感觉是单位化，向量单位化，那么顶点也就在球面上了。
![输入图片说明](https://foruda.gitee.com/images/1661444400284263097/891720cf_8668676.png "屏幕截图")


似乎就是这个MEI模型
https://zhuanlan.zhihu.com/p/317673040?ivk_sa=1024320u
![输入图片说明](https://foruda.gitee.com/images/1661444804013390146/71c6fd2a_8668676.png "屏幕截图")


vins里面确实就是用的这个MEI相机模型
![输入图片说明](https://foruda.gitee.com/images/1661445550637059978/2b1f5b04_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1661445753706730144/5ca0703b_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1661445800895377929/33e18d41_8668676.png "屏幕截图")

确实这一步就是把坐标转换到单位球面。最后乘b1 b2是转换到单位平面上。另一个观测值不用除应该是已经在单位平面上了。
https://www.zhuanzhi.ai/document/6daac5f781e7397c7c3f496706225326
![输入图片说明](https://foruda.gitee.com/images/1661445883534374444/44a9238f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1661446249107544426/a2cdb544_8668676.png "屏幕截图")


这个公式细看还是好理解的，就是乘对应旋转矩阵，加减对应平移矩阵
![输入图片说明](https://foruda.gitee.com/images/1661528007239795294/0237aecd_8668676.png "屏幕截图")

这是这个公式的详细推导
![输入图片说明](https://foruda.gitee.com/images/1661528918149591253/763e6de8_8668676.png "屏幕截图")


需要把坐标系理清楚
https://blog.csdn.net/weixin_40084095/article/details/125723182
![输入图片说明](https://foruda.gitee.com/images/1661531717615273557/6c230747_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1661532207535476069/6321b66d_8668676.png "屏幕截图")


乘四个变换矩阵是这么对应的，从Imu i坐标系到imu  j坐标系，中途是先转到world坐标系了的，这个我刚刚听视频课里面讲到了。相机坐标系到IMU坐标系的转换是通过相机到IMU的外参实现的。现在感受到这个外参的重要性了吧，以及为什么要优化这个外参。
![输入图片说明](https://foruda.gitee.com/images/1661572624665981219/3ed35c56_8668676.png "屏幕截图")
代码里面也是有这块的
![输入图片说明](https://foruda.gitee.com/images/1661580274528221242/31010a40_8668676.png "屏幕截图")


这个把旋转和平移拆开后，就看着很熟悉了。
![输入图片说明](https://foruda.gitee.com/images/1661573143779627110/f9d14021_8668676.png "屏幕截图")


计算机视觉life里面的vins课程把这块讲清楚了！！！！有时候单靠自己在这啃确实还不够。



Tbc的逆就是Tcb


视觉重投影误差已经雅可比矩阵都在这个文件里面了，其实代码还是比较简短的。
https://gitee.com/maxibooksiyi/VINS-Mono-noted/blob/master/vins_estimator/src/factor/projection_factor.cpp
![输入图片说明](https://foruda.gitee.com/images/1661586340584206510/1a960953_8668676.png "屏幕截图")



![输入图片说明](https://foruda.gitee.com/images/1661592002806656246/91ce2d4a_8668676.png "屏幕截图")


还有Vins的代码是可以选择用哪种相机模型的，不一定是那个球形的MEI模型，也可以是平面的针孔相机模型。



把3D视觉工坊里面的vins的课和计算机视觉life里面vins的课合起来看，可以发现很多点是一样的，这样看着也应该更有感觉。包括视觉重投影的误差公式，求雅可比也都是一样的。

![输入图片说明](https://foruda.gitee.com/images/1661598415854984795/3c9333bb_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1661600170310861594/6247ce60_8668676.png "屏幕截图")