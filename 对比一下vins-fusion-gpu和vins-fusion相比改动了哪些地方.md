对比一下vins-fusion-gpu和vins-fusion相比改动了哪些地方

确实就是光流法这里改为了GPU运行，你清楚了vins的原理之后，基本一下子就找到了改动的地方了。因为你现在清楚vins前端的基本流程和函数在哪里。
https://gitee.com/maxibooksiyi/vins-fusion-gpu-speed_opti/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1689037090209613097/22631f14_8668676.png "屏幕截图")

GPU同时运算的时候，它的数据存取是如何并行操作的呢。

确实就是用GPU加速光流，你看看有这个标志位  USE_GPU_ACC_FLOW
![输入图片说明](https://foruda.gitee.com/images/1689037293513348110/9ba24342_8668676.png "屏幕截图")

截取自视觉SLAM十四讲
![输入图片说明](https://foruda.gitee.com/images/1689037964565721545/49ca0bd9_8668676.png "屏幕截图")

似乎直接法也适合用GPU跑
https://zhuanlan.zhihu.com/p/377482228
![输入图片说明](https://foruda.gitee.com/images/1689037833245569432/3697c6ce_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689038034240962207/e5b1d49f_8668676.png "屏幕截图")