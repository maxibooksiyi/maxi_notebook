
![输入图片说明](https://foruda.gitee.com/images/1662186360982446224/93422a07_8668676.png "屏幕截图")

是可以基于相机和雷达的外参，直接把点云和相机图像做对应的，就可以直接知道特征点的深度信息了，这么看来视觉和激光融合看来也没有想象中的那么复杂。都可以不用基于线面的融合。
看来相机和激光之间的外参标定很重要啊。
https://cvlife.net/detail/v_62d58d33e4b050af239d735d/3?from=term_627b6d3695cb5_NWpLhJ&type=25&parent_pro_id=
![输入图片说明](https://foruda.gitee.com/images/1662192505514979293/3fabfac9_8668676.png "屏幕截图")
所以这里做好相机和雷达的标定之后，就可以得到彩色的点云信息了。livox有提供livox和相机的标定。
![](https://foruda.gitee.com/images/1662192719518407553/50e49fb0_8668676.png "屏幕截图")