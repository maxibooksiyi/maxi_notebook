现在感觉后端的核心是特征管理器，优化也好，边缘化也好，都是在维持这个，这应该是一个非常核心的数据结构，如果自己要写SLAM，也可以是这个思路，先写一个特征管理器的类，里面包含各种相关变量和函数。

所以为什么estimator下面主要是这两个cpp。主要也是两个类estimator类和featuremannger类，从面向对象的角度去看vins-fusion就会刚。
![输入图片说明](https://foruda.gitee.com/images/1668703727271252401/cb79e6af_8668676.png "屏幕截图")