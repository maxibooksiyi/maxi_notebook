看到ceres都读取的.g2o格式的数据集，我还是决定来看看g2o
http://ceres-solver.org/nnls_tutorial.html#other-examples
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/111632_3a57eb98_8668676.png "屏幕截图.png")

g2o里面给的例子有线面SLAM
https://gitee.com/maxibooksiyi/g2o/tree/master/g2o/examples
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/112015_365c8246_8668676.png "屏幕截图.png")

g2o里面也是要设定的误差函数
https://blog.csdn.net/YuYunTan/article/details/85303050
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/122114_65d185fd_8668676.png "屏幕截图.png")


《视觉SLAM十四讲》里面 g2o在第六讲讲的。



《视觉SLAM十四讲》里面用到g2o的几处地方
第六章
P192 pnp的时候用BA
P359 最后自己写个SLAM


高翔最后那个自己写的SLAM 误差和雅可比写在了这里
https://gitee.com/maxibooksiyi/slambook2/blob/master/ch13/include/myslam/g2o_types.h
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/192019_0fa3987e_8668676.png "屏幕截图.png")


由此可以看到，不管是ceres还是g2o，都需要写误差函数，雅可比，虽然雅可比也可以不写。


我真的亲手推了下这里的雅可比，是对得上的。看来当初考研的东西还在。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0724/201452_5829eb82_8668676.png "屏幕截图.png")