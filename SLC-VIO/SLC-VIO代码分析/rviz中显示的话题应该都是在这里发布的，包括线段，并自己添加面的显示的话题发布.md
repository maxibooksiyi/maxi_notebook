20221106
rviz中显示的话题应该都是在这里发布的，包括线段

https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/estimator/estimator.cpp
![输入图片说明](https://foruda.gitee.com/images/1667730232671156022/f9dcc8f0_8668676.png "屏幕截图")

结构线的显示，void pubStructuralonly( Estimator& estimator, const std_msgs::Header& header)的意思应该就是只显示结构线，确实也是这样的
![输入图片说明](https://foruda.gitee.com/images/1667730333761630780/60433d07_8668676.png "屏幕截图")

https://blog.csdn.net/ChuiGeDaQiQiu/article/details/119947080
![输入图片说明](https://foruda.gitee.com/images/1667732713375201846/f39bd63a_8668676.png "屏幕截图")

这是线条类型
![输入图片说明](https://foruda.gitee.com/images/1667732790301618843/982f0836_8668676.png "屏幕截图")

还可以设置透明度，这样弄面就比较方便了啊
https://blog.csdn.net/ChuiGeDaQiQiu/article/details/119947080
![输入图片说明](https://foruda.gitee.com/images/1667732832567157186/a7f193a5_8668676.png "屏幕截图")

线段这里关键就是给出两个端点位置就可以了
![输入图片说明](https://foruda.gitee.com/images/1667733527820420465/cad1ec71_8668676.png "屏幕截图")

一个是发线段，一个是发线段的ID序号，所以一个是type 是LINE_LIST，一个是type 是TEXT_VIEW_FACING，现在好理解了
![输入图片说明](https://foruda.gitee.com/images/1667738306265226920/96bc053b_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1667741173322494706/74418592_8668676.png "屏幕截图")


我添加的立方体的显示显示出来了，注意坐标系对
![输入图片说明](https://foruda.gitee.com/images/1667745077547556161/808f0971_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667745108280563813/21a2fa6a_8668676.png "屏幕截图")

主要是仿照着这里加了个函数
![输入图片说明](https://foruda.gitee.com/images/1667745146221270737/ad072d9c_8668676.png "屏幕截图")

改了下透明度立方体可以变为半透明的
![输入图片说明](https://foruda.gitee.com/images/1667745363645982092/3d430e38_8668676.png "屏幕截图")
也就是改这个参数，1是不透明
![](https://foruda.gitee.com/images/1667745400694280738/0f2b2eeb_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1667746146319671849/858d44c2_8668676.png "屏幕截图")

不知道可不可以设置正方体的倾斜角度。我感觉应该是可以的吧

我看了下是可以的
http://docs.ros.org/en/kinetic/api/visualization_msgs/html/msg/Marker.html
![输入图片说明](https://foruda.gitee.com/images/1667746273112028479/730b8b80_8668676.png "屏幕截图")
http://docs.ros.org/en/kinetic/api/geometry_msgs/html/msg/Pose.html
![输入图片说明](https://foruda.gitee.com/images/1667746285692554567/86737321_8668676.png "屏幕截图")

是可以把立方体弄得很薄看起来像一个面，我这里给的厚度是0.2米
![](https://foruda.gitee.com/images/1667747813812128463/30b845f8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667747851107836856/d9904c50_8668676.png "屏幕截图")

我改了下四元数，确实显示的立方体的旋转就发生了变化
![](https://foruda.gitee.com/images/1667748999112628061/57879890_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667748985101720120/824a88aa_8668676.png "屏幕截图")

我再进一步把立方体改细，看得更像面了。
![](https://foruda.gitee.com/images/1667749132105104246/e435858c_8668676.png "屏幕截图")

相关代码更改上传到了gitee
https://gitee.com/maxibooksiyi/slc-vio_ws/commit/722559291cf15b2318f70c991b9f173a298f0270



20221107
看看这种写法，似乎是可以包含多个marker然后话题发出去啊，写一次publish就可以了
![输入图片说明](https://foruda.gitee.com/images/1667830723177974155/a6f13f26_8668676.png "屏幕截图")
是本身有这种话题类型
![输入图片说明](https://foruda.gitee.com/images/1667831367880885107/f416d14f_8668676.png "屏幕截图")
http://docs.ros.org/en/kinetic/api/visualization_msgs/html/msg/MarkerArray.html
![输入图片说明](https://foruda.gitee.com/images/1667831385933826374/d9f503c3_8668676.png "屏幕截图")

照着结构线的这么改，现在这个立方体的位置可以随着线的端点而改变了，但是还没有同时显示出多个面出来。
![输入图片说明](https://foruda.gitee.com/images/1667833243637039554/09504df2_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1667833204609428529/063150af_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667833211439450216/9ef5f8de_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667833476964293452/d3d9eb3e_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1667836215346006046/8471be66_8668676.png "屏幕截图")

把id赋值那里改为变量不是固定值，这样就不会冲突了，然后多个面的显示就出来了
现在多个平面出来了！！！！
关键还是借助于MarkerArray.msg，这也是模仿上面结构线的发布来写的
![输入图片说明](https://foruda.gitee.com/images/1667836479682744971/f4f82601_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667836406546335681/8d12dfd7_8668676.png "屏幕截图")

现在改得可以所显示的平面(本质是立方体)根据线段端点的位置显示，而且借助于visualization_msgs/MarkerArray.msg类型实现了同时显示多个平面，不是一次只能显示一个了，也就是在每个结构线的一个端点上显示一个平面，同时显示这些平面的，在rviz上，这也是参考结构线的显示也就是pubStructuralonly函数里的写法改的。后面再具体优化下面显示的位置和旋转以及大小，就能初步看出一些建图效果了应该。需要在rviz里面手动添加strcutural_planes_array话题的显示，注意别忘记了。今天这弄出来的关键就是，弄清楚visualization_msgs::Marker类型和visualization_msgs::MarkerArray的用法，具体可以参考pubStructuralonly函数里markerArray的用法。


20221108
![输入图片说明](https://foruda.gitee.com/images/1667917587117307053/5b49498c_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1667918445931275077/d99cc990_8668676.png "屏幕截图")

这里可以看出，给位置的时候，给的是立方体中心的位置
![输入图片说明](https://foruda.gitee.com/images/1667919413654926276/109edeb4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667919575051401546/2fbb5bed_8668676.png "屏幕截图")
之前已经发现不完全平行了
现在改为第三十个的ric应该就是Imu到camera的旋转
![输入图片说明](https://foruda.gitee.com/images/1667920189916706707/11da1760_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667920310168597457/8f7a6dc5_8668676.png "屏幕截图")

现在新出来的面都跟结构线呈垂直关系，当然有的也呈平行关系
![输入图片说明](https://foruda.gitee.com/images/1667920358387610035/b1e90047_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1667920560025945564/3724c064_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1667920733749777537/2e6a82f9_8668676.png "屏幕截图")

也是看到这发现有多个的
![输入图片说明](https://foruda.gitee.com/images/1667921297417777256/03deb2a0_8668676.png "屏幕截图")


错了，我赋值的是飞机位姿的四元数，不是曼哈顿世界的！！！！
现在清楚为什么会跑成这样了吧


我想把这两处的注释去掉
![输入图片说明](https://foruda.gitee.com/images/1667922792797094975/a598f91f_8668676.png "屏幕截图")

这好像把灭点都画出来了？那两句确实不用，可以注释掉
![输入图片说明](https://foruda.gitee.com/images/1667923195795915261/9d7d1303_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667923209544983941/368513bc_8668676.png "屏幕截图")


端点的世界系坐标是这么得到的
![输入图片说明](https://foruda.gitee.com/images/1667923551638957180/eea26f77_8668676.png "屏幕截图")


感觉是不是根据线段的方向向量，就可以确定旋转了啊，这样不更直接一些么。而且确定了一根，另外两个根据施密特正交化也可以确定。


https://blog.csdn.net/weixin_42275416/article/details/97982965
![输入图片说明](https://foruda.gitee.com/images/1667926416007586030/8e2ec2f0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1667926427203887985/b9d8c336_8668676.png "屏幕截图")



20221109
我觉得我可以先方向向量转欧拉角，再欧拉角转四元数，欧拉角转四元数这个我之前是弄过的对吧。

![输入图片说明](https://foruda.gitee.com/images/1668006657769055449/e40cd8f6_8668676.png "屏幕截图")


现在做到和曼哈顿世界一致了，最后弄成的方式比想象中简单，没有自己去扫描先方向向量转四元数了。
![输入图片说明](https://foruda.gitee.com/images/1668009072296266741/8c4fb1e5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668009088153632619/0927d465_8668676.png "屏幕截图")

我把曼哈顿世界的四元数四个值通过函数传参从estimator.cpp传给pubStructPlane函数内部让其显示
![输入图片说明](https://foruda.gitee.com/images/1668009135269824413/981f28e2_8668676.png "屏幕截图")

主要也是从这里看出这样可以提取出Rws里的四元数
![输入图片说明](https://foruda.gitee.com/images/1668009237395734684/09d2e457_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1668009283697864176/f6c11943_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668009444619281563/c7dbc14f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668009526499807232/d12307d4_8668676.png "屏幕截图")

这么一点点对着调代码感觉还是挺有意思的。
化成这种小目标，每天前进一点点，感觉就挺好，不要堆一起然后期望一下子做好多。每个周末都抱着很高的期望。