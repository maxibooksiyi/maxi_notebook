opencv contrib里面有专门的双目立体匹配模块stereo和线条提取和匹配
还有Feature2d部分是包含用于检测，描述以及匹配特征点的算法。PL-VIO前端正好也用了Feature2d，看它引用的头文件可以发现。

https://gitee.com/maxibooksiyi/PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.h
![输入图片说明](https://foruda.gitee.com/images/1663689207896787569/0237decc_8668676.png "屏幕截图")

这个lineDetector ld(lineMethod, isROI, 0, (float)img.cols, 0, (float)img.rows); 应该是opencv里面自带的，代码里面就这一处，没有其他专门定义了。

![输入图片说明](https://foruda.gitee.com/images/1663691661015840818/8e2e1962_8668676.png "屏幕截图")

https://github.com/cnqiangfu/PL-VINS/issues/19
![输入图片说明](https://foruda.gitee.com/images/1663691844831123447/cbd683ac_8668676.png "屏幕截图")

原来如此，确实是没有定义，也不是opencv里面的
https://blog.csdn.net/ydy1107/article/details/121337321
![输入图片说明](https://foruda.gitee.com/images/1663691939749176495/efeeca09_8668676.png "屏幕截图")

PL-VIO真正的线特征提取代码在这里
https://blog.csdn.net/ydy1107/article/details/121337321
![输入图片说明](https://foruda.gitee.com/images/1663692211390104557/849514bc_8668676.png "屏幕截图")

看着没有想象中那么复杂
https://gitee.com/maxibooksiyi/PL-VIO/blob/master/feature_tracker/src/linefeature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1663692308961990525/f23744be_8668676.png "屏幕截图")


检测直线，线段，普通opencv书上是有讲的。


现在再去看opencv就有些逻辑和思路了。结合了vins前端，还有巡线，还有方框数字检测，自己改的那些提取颜色，膨胀腐蚀，canny边缘检测，aruco二维码检测结合起来，确实现在渐渐有感觉了。对opencv的大体框架有了认识，加上这么多次部署opencv，甚至交叉编译移植opencv。还是得多用多做项目，很多函数见多了，用多了，就熟悉了，就有感觉了。

opencv_contrib里面还是有不少和SLAM相关的模块的，甚至rgbd里面有视觉里程计
![输入图片说明](https://foruda.gitee.com/images/1663863656291531211/9291eb94_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663863665774215048/d9a2b347_8668676.png "屏幕截图")