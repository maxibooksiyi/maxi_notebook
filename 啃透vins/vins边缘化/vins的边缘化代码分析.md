
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1671366040927286080/6571c962_8668676.png "屏幕截图")

在marginalization_factor.cpp的  void MarginalizationInfo::marginalize()函数里面，会更新先验残差项。
![输入图片说明](https://foruda.gitee.com/images/1671366189688013864/050f06ca_8668676.png "屏幕截图")
https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1671366578452910518/c44983d6_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1671367652307513615/ae45f864_8668676.png "屏幕截图")


这里看似乎边缘化和后端优化不是同时执行的
https://blog.csdn.net/hltt3838/article/details/109649675?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1-109649675-blog-119800560.pc_relevant_multi_platform_featuressortv2dupreplace&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1671374251882632110/7a2b10da_8668676.png "屏幕截图")