
部署LVI-SAM
部署gtsam

在我自己笔记本ubuntu上编译到这步就卡死了。
![输入图片说明](https://foruda.gitee.com/images/1662185688881259372/4a5c559c_8668676.png "屏幕截图")


LVI-SAM既要装gstam也要装ceres，可能是因为，VIO-SAM基于gstam  vins-mono基于ceres。


感觉是不是激光SLAM的环境部署起来都比较快啊。前端基本没什么，后端装个优化库。


我在公司笔记本Ubuntu上编译了下，到百分之43也卡死了，这个看来编译确实吃内存啊。
![输入图片说明](https://foruda.gitee.com/images/1662351785685912135/4d19ade3_8668676.png "屏幕截图")

经常多吃卡死，重启，继续编译，终于在公司笔记本Ubuntu上编译完了，看来确实在装了vins-fusion的环境下再二进制装下gstam（readme里面有给安装命令）就环境上没有问题了，可以编译通过。
![输入图片说明](https://foruda.gitee.com/images/1662356338477332859/0d301b61_8668676.png "屏幕截图")