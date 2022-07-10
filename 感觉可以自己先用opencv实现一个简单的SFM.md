![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/211403_0f6c5e37_8668676.png "屏幕截图.png")
最开始是从这里受到启发，想着自己基于opencv来弄，拍自盐粒的《SLAM中的几何与学习方法》
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/211425_b0c34d23_8668676.png "屏幕截图.png")



https://blog.csdn.net/weeeeeida/article/details/101758334
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/180514_3ada95b4_8668676.png "屏幕截图.png")
https://www.bilibili.com/read/cv16626869
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/180605_f571c7f8_8668676.png "屏幕截图.png")

vins初始化里面的SFM就是用的cv::solvePnP函数
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/214354_c13950ef_8668676.png "屏幕截图.png")

自己用opencv实现简单的深度图
https://blog.csdn.net/m0_60720377/article/details/121356261
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/180842_4c958cb5_8668676.png "屏幕截图.png")


还有对吧，有没有基础简单的基于opencv的双目SLAM呢，对吧。效果差点没有关系i，有个基础demo都可以，哪怕没后端优化。我希望有个一两百行代码实现的这么一个
https://download.csdn.net/download/weixin_42682754/27437205
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/180932_fff371aa_8668676.png "屏幕截图.png")

https://blog.csdn.net/heyijia0327/article/details/61682150
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/181217_4072da48_8668676.png "屏幕截图.png")


还真搜到一个
https://gitee.com/li_xi_yu/mono-vo/tree/master
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/181347_a9e1834b_8668676.png "屏幕截图.png")
就这么点代码，基于opencv实现的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/181456_584cb376_8668676.png "屏幕截图.png")
知道的人还不少，它的演示视频有人搬到B站上https://www.bilibili.com/video/BV13T4y1v7gw?spm_id_from=333.337.search-card.all.click
https://github.com/avisingh599/mono-vo
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/193944_ef232347_8668676.png "屏幕截图.png")
在我的Ubuntu18.04 opencv3.2.0上可以编译完成，也就是我自己笔记本Ubuntu上。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/201954_82eecb35_8668676.png "屏幕截图.png")


一个简单的视觉里程计实现
https://gitee.com/maxibooksiyi/monoVO-python
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/194932_d3c55a34_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/195002_ace01dc9_8668676.png "屏幕截图.png")
readme里面说
Search "cv2.findEssentialMat", "cv2.recoverPose" etc. in github, you'll find more python projects on slam / visual odometry / 3d reconstruction

findEssentialMat可能是得到本质矩阵，作为recoverPose的输入参数。
recoverPose是得到两幅图像之间的相对位姿，也就是旋转和平移矩阵。

这里也看到基于本质矩阵来计算RT
https://mp.weixin.qq.com/s/oCYSd5pE_H_3zZYnWeUWZw
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/013501_6885312b_8668676.png "屏幕截图.png")

看来这样是用opencv去计算两幅图像之间相对位姿的通用做法
https://www.zhihu.com/question/33558601?sort=created
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/014109_e1791036_8668676.png "屏幕截图.png")

怪不得看到vins-mono在舒适化的SFM的时候用到了cv::solvePnP函数，这里用到了cv::solvePnP函数，在用opencv估计相机位姿的时候。话说我做二维码定位的时候是不是也是的。
http://cn.voidcc.com/question/p-otukfjvy-ut.html
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/014338_7ba9a228_8668676.png "屏幕截图.png")

原来《视觉SLAM十四讲》里面就是这么讲的！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！
https://www.freesion.com/article/179091504/
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/014849_18ddd896_8668676.png "屏幕截图.png")


似乎主要是用cv2.recoverPose这个函数实现的，看来真的可以用一些opencv函数快速实现
https://blog.csdn.net/u011341856/article/details/104116263
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/200656_bc71d6ec_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/200801_249cdd1e_8668676.png "屏幕截图.png")
mono-vo里面也是的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/211630_74c4eb66_8668676.png "屏幕截图.png")

还真有ROS版本的mono-vo，那这样我可以比较方便用在真实摄像头上了
https://gitee.com/maxibooksiyi/ros_mono_vo
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/213430_d740eca2_8668676.png "屏幕截图.png")


能自己写就比较灵活自如了，就像T265定点不用vision_to_mavros


这里也说vins-mono前端很多直接用的opencv函数
https://mp.weixin.qq.com/s/iMu_MCDW8LUE6qVbGXLBYA
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/013600_584e6e6c_8668676.png "屏幕截图.png")

《学习OpenCV3》
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/203812_e3234501_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/203752_a52dc5a8_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0702/204957_df2a9591_8668676.png "屏幕截图.png")



这么来看VSLAM可以分解为  opencv的多视图几何+ 非线性优化 。分解为传统的基础问题。


vins-mono前端用的特征点的光流跟踪，应该也是用的opencv的API


似乎vins前端就做了个光流跟踪特征点？都没有计算两帧图像之间的相对位姿？（不，后来看是有的！前端好歹是里程计啊）
https://gitee.com/maxibooksiyi/VINS-Mono-Learning/blob/master/feature_tracker/src/feature_tracker.cpp
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/103919_1ef07350_8668676.png "屏幕截图.png")


从这看，前端是建立的视觉的重投影误差约束还有IMU的约束，弄出这些给后端进行优化。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/105311_d614a7b8_8668676.png "屏幕截图.png")

我在vins-mono里面搜solvePnP函数
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/120556_51732dfb_8668676.png "屏幕截图.png")

vins的前端似乎只跟踪了特征点，没有计算出位姿的（看崔华坤的pdf还有vins-mono代码解析课程）（不，后来看是有的！前端好歹是里程计啊）

我感觉做过3D视觉或者做过SFM的再来做SLAM会比较轻松，前端几乎是一样的。
而且你发现3D视觉重建也是有BA的，是不是可以认为SLAM是从3D视觉重建里面发展出来的。体系也是继承而来。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/133652_f678b058_8668676.png "屏幕截图.png")


vins-mono后面每帧图像进来后，计算位姿应该是在三角化这里
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/152300_3e734f0e_8668676.png "屏幕截图.png")
vins-mono三角化部分的代码是自己写的，不是用opencv的函数
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/174702_0abce2e8_8668676.png "屏幕截图.png")
看来我需要弄清楚 三角化和pnp之间的关系
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/152531_9d020cbe_8668676.png "屏幕截图.png")
https://blog.csdn.net/potxxx/article/details/86760267
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/152822_59616a0b_8668676.png "屏幕截图.png")
https://hermit.blog.csdn.net/article/details/104469152?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-1-104469152-blog-86760267.pc_relevant_aa&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-1-104469152-blog-86760267.pc_relevant_aa&utm_relevant_index=1
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/160117_25984dfc_8668676.png "屏幕截图.png")

现在明白为什么又有三角化又有pnp了，现在很多东西可以打通和理解了。明白了这些之后，你再去弄线特征，也才知道该怎么弄


前端基本就可以理解为，直接基于图像确定各个图的位姿的。原理就是依靠多视图几何那套来的。所以前端叫视觉里程计。你可以先实现一个基于点线特征的视觉里程计，不加后端优化的，这是完全可以的，也可以阶段性推进自己的工作。
下面拍自《视觉SLAM十四讲》P354
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/214421_6b5f891a_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/223551_3bfc8bff_8668676.png "屏幕截图.png")

可以结合这个来理解vins前端的光流跟踪特征点，三角化，以及和后端优化之间的逻辑关系。这个感觉和vins的很类似。
拍自《视觉SLAM十四讲》P354
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/221338_e7cb5c4d_8668676.png "屏幕截图.png")



《视觉SLAM十四讲》里面确实有说到《计算机视觉中的多视图几何》这本书
拍自《视觉SLAM十四讲》P3
![输入图片说明](https://images.gitee.com/uploads/images/2022/0710/112959_0edc43df_8668676.png "屏幕截图.png")