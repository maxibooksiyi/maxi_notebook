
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


https://gitee.com/maxibooksiyi/VINS-FUSION-leanrning/blob/master/vins_estimator/src/factor/marginalization_factor.cpp
![输入图片说明](https://foruda.gitee.com/images/1671375592566466064/35f68713_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/VINS-FUSION-leanrning/blob/master/vins_estimator/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1671376172220789397/3fa1ac21_8668676.png "屏幕截图")


上面说边缘化和后端优化不在一起应该是那个意思，边缘化就是指更新先验残差项和雅克比的过程，更新完了残差项和雅克比最终还是作为先验残差项和视觉残差项以及IMU残差项一起在ceres做后端优化了的，这个看代码看得出来。
边缘化是指每滑动窗口移动一次，就得执行一次边缘化，它和后端优化是两个概念！！！！！！！在后端优化的时候，先验残差项还是一起进行优化的。
只是每次滑动窗口移动（有帧被丢掉了），先验残差项的残差和雅可比就得更新，用更新的残差和雅可比参与到ceres优化里面。
从上面两处代码是可以看出这一点的。
下面这个图也可以说明这一点、
也就是边缘化过程是更新先验残差项的残差和雅可比，不更新优化变量的值，更新优化变量的值是在ceres优化的时候更新的。
![输入图片说明](https://foruda.gitee.com/images/1671376336497222226/3c34e88a_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1671376020286637833/650baa95_8668676.png "屏幕截图")


可以明显感受到后端的核心就是维护那个滑动窗口。