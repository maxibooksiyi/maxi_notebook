从零手写VIO里面关于前端的一些信息

可以看出前端肯定是要估计相机位姿的，而且初始化完了就是跟踪，还要提取关键帧送到后端去优化。

![输入图片说明](https://images.gitee.com/uploads/images/2022/0706/233449_701cd8c6_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2022/0706/233458_157af2f4_8668676.png "屏幕截图.png")


![输入图片说明](https://images.gitee.com/uploads/images/2022/0706/233436_c1a45eda_8668676.png "屏幕截图.png")


高翔自己写SLAM的前端的流程

这里说根据光流结果计算图像位姿？
![输入图片说明](https://images.gitee.com/uploads/images/2022/0706/234822_c8741d9a_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0706/233754_b8d68216_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0706/234837_c62569ac_8668676.png "屏幕截图.png")


从这看光流跟踪的特征点，最后开始靠对极几何 pnp 或者ICP来估计相机位姿了
![输入图片说明](https://images.gitee.com/uploads/images/2022/0706/234321_484f5f1d_8668676.png "屏幕截图.png")

从零手写VIO课程视频这里说  这里说完成初始化后，再来一帧图像是pnp （虽然PPT上没有写）
![输入图片说明](https://images.gitee.com/uploads/images/2022/0709/110714_5b591d94_8668676.png "屏幕截图.png")


给后端提供优化的初始值，是因为优化的时候都是需要从一个初始值优化！！！！初始值是这个含义，这也更加说明，前端肯定是要算出一个位姿出来的！！！
![输入图片说明](https://images.gitee.com/uploads/images/2022/0709/121246_d9711478_8668676.png "屏幕截图.png")
这里也说了一个良好的初始值对优化问题十分重要！！！！！！！！前端就是通过ICP PNP之类的算法给后端提供优化初始值的！！！！！
![输入图片说明](https://images.gitee.com/uploads/images/2022/0709/172121_ef26de4a_8668676.png "屏幕截图.png")

这里也说了做后端BA的话，这些值是已知的。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0709/220455_68644203_8668676.png "屏幕截图.png")