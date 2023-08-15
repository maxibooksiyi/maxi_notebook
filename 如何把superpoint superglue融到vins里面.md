如何把superpoint superglue融到vins里面

最理想的，superglue就是一个函数调用即可，输出的是匹配好的结果，直接取缔vins光流跟踪的结果。

最好就是有C++版的superglue

https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/featureTracker/feature_tracker.cpp
![输入图片说明](https://foruda.gitee.com/images/1692095907745837888/9c65b184_8668676.png "屏幕截图")