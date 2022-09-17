vins的前端确实就起到特征点跟踪的作用，没有算pnp，所以也就叫featureTracker 
https://gitee.com/maxibooksiyi/VINS-Fusion/tree/master/vins_estimator/src
![输入图片说明](https://foruda.gitee.com/images/1663381762138841940/b9808149_8668676.png "屏幕截图")

前端给后端发的这些
![输入图片说明](https://foruda.gitee.com/images/1663382016169324860/e39f7f53_8668676.png "屏幕截图")


在vins代码里面搜pnp会发现是 在关键帧那里做pnp，并不是所有帧都做pnp，似乎是这样。看错了，那个ketfame.cpp是在回环模块里面的
看来看去pnp似乎主要还是在初始化那里
![输入图片说明](https://foruda.gitee.com/images/1663382105417061594/2bd13c35_8668676.png "屏幕截图")