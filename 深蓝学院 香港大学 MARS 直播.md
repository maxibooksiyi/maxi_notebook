

地图很大的时候运行速度很慢,没法在无人机上用，鲁棒性和精度也不够，然后基于此提出FAST-LIO，比LINS好

用新的方法计算卡尔曼增益


FASTLIO基础上出了FASTLIO2，算得更快了，没有特征点提取了。

用KTTREE来维护地图的更新，解决传图方法地图越来越大，耗时越来越长。

![输入图片说明](https://foruda.gitee.com/images/1673872760141910353/875b90c0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1673872789049764657/5f9e6e9a_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1673872804487311964/729cbd64_8668676.png "屏幕截图")

FASTLIO2和其他比的优势是增量式KT Tree的引进