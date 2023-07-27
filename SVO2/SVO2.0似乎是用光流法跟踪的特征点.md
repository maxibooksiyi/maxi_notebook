SVO2.0似乎是用光流法跟踪的特征点
所以说SVO融合了特征点法，光流法，直接法？
https://zhuanlan.zhihu.com/p/28479156
![输入图片说明](https://foruda.gitee.com/images/1690390188929969363/999ebf52_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690390246250218696/d768e4c6_8668676.png "屏幕截图")


不对，第一步先直接法估计出相机位姿，这个直接法可能是针对的整张图片的，第二步，光流，第三步

但是这又怎么理解呢？
https://blog.csdn.net/weixin_41469272/article/details/121425415
![输入图片说明](https://foruda.gitee.com/images/1690390724223474158/901bed70_8668676.png "屏幕截图")

https://blog.csdn.net/xiaoxiaowenqiang/article/details/80720767/
![输入图片说明](https://foruda.gitee.com/images/1690391238090402007/7c257aee_8668676.png "屏幕截图")

特征点，光流跟踪，跟踪完不用重投影约束，而是最小光度误差约束！！！


https://blog.csdn.net/heyijia0327/article/details/51649082/

这个似乎解释得清楚了一些，确实还是第一步先直接法，第二步用类似于光流的方法跟踪特征点，第三步基于跟踪的特征点做类似于BA的更进一步优化。但它是把pose和point分开优化的，速度更快。
https://www.zhihu.com/question/39904950
![输入图片说明](https://foruda.gitee.com/images/1690420086884495646/3d42b746_8668676.png "屏幕截图")

这个也是这么说
https://www.zhihu.com/question/39904950
![输入图片说明](https://foruda.gitee.com/images/1690422680759307111/831ff793_8668676.png "屏幕截图")

这个也是的
https://www.zhihu.com/question/39904950
![输入图片说明](https://foruda.gitee.com/images/1690422815494640803/05f0ea32_8668676.png "屏幕截图")


最开始用的稀疏直接法，稀疏直接法，选点怎么匹配的？两帧上面，还是说就固定位置？看来你稀疏直接法就没有弄明白啊。
好像是的啊，就随机取点，位置相同就可以了。
稀疏还是稠密关键是对稀疏还是稠密的点做深度估计。

似乎直接法就是光流法倒过来！！！！这感觉和SVO的思路很像啊
截图自《视觉SLAM十四讲》8.4.1
![输入图片说明](https://foruda.gitee.com/images/1690423318322759567/17ebd5db_8668676.png "屏幕截图")

通过优化光度误差找到匹配的像素点位置！！！！！！！优化出了匹配的像素点位置，自然也就能优化得到相机位姿！！！！！！两者同时进行的。
![输入图片说明](https://foruda.gitee.com/images/1690423474215706583/ea0dd6cf_8668676.png "屏幕截图")

那SVO相当于在跑完了直接法的基础上，再用特征点法进一步优化下
这里说直接法计算特征点在下一时刻的图像的位置，可以理解了对吧。最小化光度误差是可以得到。
![输入图片说明](https://foruda.gitee.com/images/1690423652581144733/b8bd6542_8668676.png "屏幕截图")

似乎不管是特征点法还是直接法，都得靠三角测量恢复特征点或者像素点深度！！！！！！
https://www.zhihu.com/question/39904950
![输入图片说明](https://foruda.gitee.com/images/1690423814402768927/9609d236_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690424069660967113/2177bfa7_8668676.png "屏幕截图")

SVO是画格子检测特征点
![输入图片说明](https://foruda.gitee.com/images/1690427393912096770/15faaad9_8668676.png "屏幕截图")


可能SVO第一步的直接法优化结果里面没有得到像素匹配结果？和普通直接法有些差异？

所以直接法的优化目标里面有没有像素坐标或者深度？还是只优化相机位置？我估计只有相机位置，基于优化出的相机位置反解出像素匹配关系
https://zhuanlan.zhihu.com/p/538693724
![输入图片说明](https://foruda.gitee.com/images/1690430100014830112/ac215c69_8668676.png "屏幕截图")
你求出相机位置其实就可以了对吧。

稀疏直接法肯定要找到下一帧匹配的像素点啊。不然怎么计算

看下DSO的原理
https://blog.csdn.net/aaronmorgan/article/details/80380810
![输入图片说明](https://foruda.gitee.com/images/1690431311770230413/f748dca7_8668676.png "屏幕截图")


SVO点深度应该不是三角化，而是深度滤波
似乎DSO和SVO都用到了深度滤波器，像素点的深度没有那么简单确定的。