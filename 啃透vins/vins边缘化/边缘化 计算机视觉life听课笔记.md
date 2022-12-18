边缘化 计算机视觉life听课笔记

边缘化是这个讲师在看vins-mono代码里面花的时间最多的。

边缘化部分没有调用ceres的接口，操作也不是特别复杂。

由于没有借助任何第三方库，所以每一个细节都是手写的代码来实现的。所以这部分代码在当时阅读给我带来了挺多的困扰。这些困扰都被解决了。


![输入图片说明](https://foruda.gitee.com/images/1662868941544757249/72ba9ba0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662869386647318993/e46eb85f_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1662869700985294408/50aa2e21_8668676.png "屏幕截图")
还是这里给讲清楚了！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1662869932198457394/cdd4bff6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662876207171881366/ea1be8b2_8668676.png "屏幕截图")

第一帧的地图点也会边缘化掉。

我感觉边缘化还是用到了ceres里的一些东西的吧
![输入图片说明](https://foruda.gitee.com/images/1662892821551215074/9e0ea466_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1662899797603333874/e1a88b2f_8668676.png "屏幕截图")

根据H和g把δx求出来，我们实际上实现了一个手写后端的这么一个过程。解方程把δx解出来然后做一个迭代。这个地方改一改就可以实现手写VIO后端的这么一个事情（看来自己手写VIO后端也没有那么难？从零手写VIO给出的示例代码就是没有用ceres的对吧）
![输入图片说明](https://foruda.gitee.com/images/1662901108333341903/6e591f99_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662901243134632069/1c43937f_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1662902379010258990/f60f0743_8668676.png "屏幕截图")
上面红框内代码对应下面红框内的矩阵
![输入图片说明](https://foruda.gitee.com/images/1662902401681357008/9199fd6c_8668676.png "屏幕截图")

似乎是边缘化自己有专门一个evaluate函数，输入是参数，残差，雅可比。
![输入图片说明](https://foruda.gitee.com/images/1662910521729499294/e7fe9850_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1662911882011226846/1348ebae_8668676.png "屏幕截图")


vins论文里面有讲到FEJ对整个VIO的影响不是很大，因此不用做特殊的处理，只用做一些简单常规的处理就行了。


雅可比是不变的
这里也是说雅可比不变
https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
[图片上传中…(image-UXM60hlimwGcRz7a73EV)]
![输入图片说明](https://foruda.gitee.com/images/1671376425613298395/5bb14e87_8668676.png "屏幕截图")