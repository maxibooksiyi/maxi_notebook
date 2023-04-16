从类的角度看vins-fusion和SLC-VIO

特征管理器有专门的类featuremanager和相应的成员函数，特征管理器类代表滑窗里的总的特征，成员函数代表着对滑窗的一些操作。


前端也有专门的特征跟踪的类。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/line_feature/line_feature_tracker/src/linefeature_tracker.h


类就包含了数据结构和算法。

你需要数据结构有数据结构，你需要函数操作有函数操作。所以建个全局数据结构存放滑窗内这些，不如建个类


残差也有残差专门的类


我这么简单地整理一下。从类的角度去看vins-fusion就会比较清晰。
![输入图片说明](https://foruda.gitee.com/images/1681618099110505670/975bce52_8668676.png "屏幕截图")