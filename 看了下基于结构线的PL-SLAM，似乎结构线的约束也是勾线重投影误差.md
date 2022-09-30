看了下基于结构线的PL-SLAM，似乎结构线的约束也是构建重投影误差，只是这个重投影，可能是结合了先验信息的重投影。

https://github.com/xubogithub/Structural-and-Non-structural-line/blob/master/src/factor/plucker_projection_factor.cpp

或者优化的时候加入了线特征向量去进行优化？
https://blog.csdn.net/ydy1107/article/details/123590437
![输入图片说明](https://foruda.gitee.com/images/1664542599986971553/77393ccd_8668676.png "屏幕截图")


基于先验信息得到残差，先验信息相当于估计值，观测值就是观测值，两个一减，就得到残差就可以优化了。
![输入图片说明](https://foruda.gitee.com/images/1664542953981644804/ea4dfa3a_8668676.png "屏幕截图")