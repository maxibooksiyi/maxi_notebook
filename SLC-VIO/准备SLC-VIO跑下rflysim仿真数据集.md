看来我这readme写得还比较详细
https://gitee.com/maxibooksiyi/slc-vio_ws
![输入图片说明](https://foruda.gitee.com/images/1677582747446403491/4d777389_8668676.png "屏幕截图")

yaml文件的话应该找到那个主yaml文件就可以了，主yaml文件有两个单目内参的yaml文件名称

我之前跑D435i的bag包是放这里了，现在改跑仿真的包，应该放对应跑仿真时候vins的配置文件就可以了。
![输入图片说明](https://foruda.gitee.com/images/1677583388456427564/1b0a51df_8668676.png "屏幕截图")


那么剩下的就是录包，和改话题的事情了。


ubuntu端用这个sh脚本可以搞定，windows端就是正常起vins-ego传图的操作。
![输入图片说明](https://foruda.gitee.com/images/1677588836208985521/bbaa8f05_8668676.png "屏幕截图")

bag包录完了有八百多兆，我的天，讲道理一分钟都没有。。
![输入图片说明](https://foruda.gitee.com/images/1677588867710699944/ff665af6_8668676.png "屏幕截图")

所用的配置文件我当初备份在这里，也是郭定给的配置文件。
https://gitee.com/maxibooksiyi/maxitest_ws/tree/for_rflysim_vinsfusiongpu_ego_on_NX/src/vins-fusion-gpu-speed_opti/config/maxidroneyee_simulation_camera_with_imu


line_feature改话题名
![输入图片说明](https://foruda.gitee.com/images/1677594192739463155/a13fa05a_8668676.png "屏幕截图")

时间戳不能从bag包的时间开始，得按照话题里面实际的，是从0，所以....
![输入图片说明](https://foruda.gitee.com/images/1677596971456758144/832275d4_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677597038697777781/9f997aed_8668676.png "屏幕截图")
而且这如果是60，实际只能跑几秒钟，我改为600就能跑完了，应该是可能他们仿真时间跑得比实际时间快些。
![输入图片说明](https://foruda.gitee.com/images/1677597274396724360/13d28042_8668676.png "屏幕截图")


rosbag record -O rflysim_stereo_imu_20230228_1_line.bag /linefeature_tracker/linefeature_1 /linefeature_tracker/linefeature_2 /linefeature_tracker/linefeature_3


![输入图片说明](https://foruda.gitee.com/images/1677598882413174668/30b69f14_8668676.png "屏幕截图")

rflysim仿真数据集跑完了，感觉建出的地图也不理想，压根没有几条线。。。。当然位姿没有飘。理想和显示差得挺大，我要么试试把那个红线标准降低？
![输入图片说明](https://foruda.gitee.com/images/1677598489053727450/7dfe98be_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677598564107955654/817e60b7_8668676.png "屏幕截图")

我看基本是在一个平面的，位置估计得应该是OK的
![输入图片说明](https://foruda.gitee.com/images/1677599692548430127/e0f7b484_8668676.png "屏幕截图")


要不试试。让无人机停的时间长一点，是不是好点？


我先改下这个试试？
![输入图片说明](https://foruda.gitee.com/images/1677606388617877518/6d1aa0df_8668676.png "屏幕截图")
我把8改为2之后确实红线多了，但是还是没有那么整齐，没能很好体现轮廓特征。
![输入图片说明](https://foruda.gitee.com/images/1677606664111551083/40146e04_8668676.png "屏幕截图")

可以跑rflysim路的双目IMU bag包的SLC-VIO已经上传git了
https://gitee.com/maxibooksiyi/slc-vio_ws/commit/f54bf9ccb418206c4a3ca653b94283f0e73a76c3