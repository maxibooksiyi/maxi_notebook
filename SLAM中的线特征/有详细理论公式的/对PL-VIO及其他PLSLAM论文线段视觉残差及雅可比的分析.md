对PL-VIO线段视觉残差及雅可比的分析
https://blog.csdn.net/weixin_43849505/article/details/125855461?spm=1001.2101.3001.6650.6&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-6-125855461-blog-103119283.pc_relevant_multi_platform_whitelistv3&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-6-125855461-blog-103119283.pc_relevant_multi_platform_whitelistv3&utm_relevant_index=7
![输入图片说明](https://foruda.gitee.com/images/1661615128506115694/a7cb3f54_8668676.png "屏幕截图")

它的优化变量有哪些

从论文里面的描述和公式看，应该是两个部分的优化变量，一个是相机或者说IMU的位姿，一个是线的参数，可能就像对路标点位置的优化。那说白了就是同时优化调整相机和路标点位姿，这个很好理解，这确实也是最简单最基础的模式。
公式基于链式法则消去那些量之后，实际就是对两个进行求偏导。
![输入图片说明](https://foruda.gitee.com/images/1661616136712286418/679cca21_8668676.png "屏幕截图")

盐粒的《SLAM中的几何与学习方法》里面也是有相关说明的，虽然公式没有显示出来，但是从文字里面依旧可以显示出一些的。
![输入图片说明](https://foruda.gitee.com/images/1661618888268494039/9bda1098_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1661618929830816027/4baa1471_8668676.png "屏幕截图")

确实优化变量就是这两块
![输入图片说明](https://foruda.gitee.com/images/1661619523552457537/4c942459_8668676.png "屏幕截图")


这篇带有结构线的SLAM论文也是在线特征的重投影误差上只优化了三维空间点坐标和相机位姿，确实这是最基础的，也没必要求麻烦加太多其他优化变量
![输入图片说明](https://foruda.gitee.com/images/1661668365123345597/7fffdef7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1661668473575073296/ef479b38_8668676.png "屏幕截图")

这片2021年地大的点线SLAM论文也是的
![输入图片说明](https://foruda.gitee.com/images/1661668554822637122/a6f8c7dc_8668676.png "屏幕截图")


其实视觉SLAM十四讲里面BA也是同时优化路标点和相机位姿对吧，这可能是基础SLAM的标配。可能是vins弄复杂了一些。


这篇经典的被引用很多的浙大2017的点线SLAM论文里面，点线方面的雅可比也是求的三维点和相机位姿的雅可比。
![输入图片说明](https://foruda.gitee.com/images/1661668848532599379/8b240e2b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1661668866875390728/e0b8948e_8668676.png "屏幕截图")



清楚了这些，基本点线SLAM的后端残差雅可比你可以写出来了。


所以真正把这一个小点啃透还是很有意思的，不要老是想弄一些高大上的。


清楚这个线特征的误差和雅可比的计算之后，加上这方面的代码应该也不复杂我觉得。