看vins代码，我感觉我们可以先不求多，比如就先专心只啃一个feature_tracker.cpp，这样心态也不用那么炸，就像最重要的事情只有一件，你先选出一个cpp去啃透了先。


咬烂嚼碎，集中兵力攻一个点我觉得还是可以攻下来的。


真正去细看feature_tracker.cpp没有想象中的那么困难和可怕。特别是在已经清楚了vins前端原理的基础上，前端就是给后端提供投影坐标和对应速度的对吧。你具体去细看每一个函数，没有想的那么难，个把小时就可以把这个cpp弄清楚了。
真正去细看代码没有那么可怕。


先自己看一遍代码，再去看别人的代码讲解好些


重投影误差分为三种情况。一个相机的两帧图像，两个相机的一帧，两个相机的两帧。
https://gitee.com/maxibooksiyi/VINS-Fusion/tree/master/vins_estimator/src/factor
![输入图片说明](https://foruda.gitee.com/images/1663432224018321793/c4f0f436_8668676.png "屏幕截图")

projection是投影的意思
![输入图片说明](https://foruda.gitee.com/images/1663435129388038686/fc53d34c_8668676.png "屏幕截图")
自己看代码也想写注释，这样自然就有注释版的vins了。


而且我发现那些函数名称都起得标准，基本看一眼函数名称，就知道这个函数是做什么的了。

主要还是把原理看懂了再来看代码确实是要轻松不少。


新来的一帧是否关键靠这个
https://gitee.com/maxibooksiyi/VINS-Mono-noted/blob/master/vins_estimator/src/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1663438372338089821/40b065b0_8668676.png "屏幕截图")


通过看代码，又确认清楚了一个东西！！！！
![输入图片说明](https://foruda.gitee.com/images/1663447434258946646/b2132699_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663447409525446885/1a8bea51_8668676.png "屏幕截图")