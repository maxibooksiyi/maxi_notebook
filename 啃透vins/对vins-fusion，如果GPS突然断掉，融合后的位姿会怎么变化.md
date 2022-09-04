对vins-fusion，如果GPS突然断掉，融合后的位姿会怎么变化

没有值相当于没有残差，那就没有后面的融合了，那会不会继续发出位姿话题呢。

如果GPS的信号很差又会怎么样呢。


vins fusion代码里面似乎是，只有有GPS位姿输入进去才会触发优化。首先没有GPS话题，连回调函数都不会调用，GPS队列里面也没有值，是不会触发优化的。

但是如果有值或者是比较差的值呢，精度比较低，对应协方差也会比较低就。

https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/global_fusion/src/globalOptNode.cpp
![输入图片说明](https://foruda.gitee.com/images/1662269086051684944/876d7f5a_8668676.png "屏幕截图")