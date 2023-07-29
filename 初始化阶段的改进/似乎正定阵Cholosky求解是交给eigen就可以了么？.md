似乎正定阵Cholosky求解是交给eigen就可以了么？

![输入图片说明](https://foruda.gitee.com/images/1684402020099742974/48f95a9a_8668676.png "屏幕截图")


还有他们怎么清楚那些矩阵是正定阵呢？

Hx=b是否就是指这个？
这里求解增量方程，是因为求解的x就是增量，求解出的增量再去更新对应变量。
![输入图片说明](https://foruda.gitee.com/images/1684402128596345893/724d142b_8668676.png "屏幕截图")

https://blog.csdn.net/qq_24884193/article/details/119240584
![输入图片说明](https://foruda.gitee.com/images/1684402248108547547/3285a220_8668676.png "屏幕截图")

求陀螺仪零偏的代码看到过这个啊
https://zhuanlan.zhihu.com/p/465689538
![输入图片说明](https://foruda.gitee.com/images/1684402292298536723/992ffe1c_8668676.png "屏幕截图")

https://zhuanlan.zhihu.com/p/606564397
![输入图片说明](https://foruda.gitee.com/images/1684402480414616752/16d18e16_8668676.png "屏幕截图")


它和优化以及边缘化的本质是一样的么


其中H 和b都是雅可比矩阵J可以算出来的？

看了下视觉SLAM十四讲

BA  边缘化 ，似乎都是算Hx=b。

你得好好理一理了。

本质就是让残差项为0嘛，那就可以写出一个 fx- gx =0
那就是求这个方程？
那似乎就是这个思路啊，写出残差式子，然后转为Hx=b的形式求解，ceres也是这样的对吧。 那我什么要迭代求解呢？没有唯一解？
![输入图片说明](https://foruda.gitee.com/images/1684405152489241473/393c0e14_8668676.png "屏幕截图")

似乎这是求解最小二乘问题的标准形式，最小二乘问题最后可以化为 Hx=b的形式，然后求解。
![输入图片说明](https://foruda.gitee.com/images/1684410535633807459/689b12dd_8668676.png "屏幕截图")

最小二乘本质就是个超定方程！！！！！
https://www.zhihu.com/question/37031188/answer/2041682439
![输入图片说明](https://foruda.gitee.com/images/1684410661655382986/9efd053d_8668676.png "屏幕截图")

拍自《视觉惯性SLAM理论与源码解析》P59
![输入图片说明](https://foruda.gitee.com/images/1686473322996007477/ae1863d8_8668676.png "屏幕截图")

现在知道为什么用Cholesky 分解了吧，所以基于非线性优化估计陀螺仪零偏，就是求一个超定方程，用最小二乘的方式求，Cholesky 分解只是求超定方程的一个基础操作。
![输入图片说明](https://foruda.gitee.com/images/1690533322489991581/12803cc0_8668676.png "屏幕截图")


拍自《视觉惯性SLAM理论与源码解析》P57 P59
![输入图片说明](https://foruda.gitee.com/images/1690640382816972613/4218de4d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690639947538962141/596f92bb_8668676.png "屏幕截图")