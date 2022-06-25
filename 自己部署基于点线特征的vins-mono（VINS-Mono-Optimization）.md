自己部署基于点线特征的vins-mono 
也就是这个
https://gitee.com/maxibooksiyi/VINS-Mono-Optimization/tree/master

![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/145336_961d5a46_8668676.png "屏幕截图.png")

catkin_make编译出现了这种报错
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/145647_e569a5fd_8668676.png "屏幕截图.png")
https://blog.csdn.net/wwlhz/article/details/103799247
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/145726_41c1f9ba_8668676.png "屏幕截图.png")
https://www.guyuehome.com/15473
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/145846_42e33ab5_8668676.png "屏幕截图.png")


可以看到报错都是在线这部分，也就是他们改动了的部分

我在这里加上这几句之后，再编译，还有报错，但是编译进度比之前前进了一些，可能是解决了部分报错
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/150237_832d41d8_8668676.png "屏幕截图.png")

但是我看最开头的报错居然是我添加的代码
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/150357_956e71eb_8668676.png "屏幕截图.png")

我这回改成这样，再编译编译完了，我之所以保留namespace cv是因为看到添加这个编译进度还是往前了的，说明有用，虽然using std::vector;这句有报错，那我就把这句注释掉，保留namespace cv，同时加上 https://www.guyuehome.com/15473 这里的方法，因为这里的一些报错和我出现的报错几乎一样
再说一下，编译和普通功能包一样，在工作空间下catkin_make
```
#include <vector>
#include <opencv2/core/core.hpp>
using namespace std;
namespace cv
{
    //using std::vector;
}
```

![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/150618_594a1be6_8668676.png "屏幕截图.png")

那剩下看看怎么运行起来。
https://gitee.com/maxibooksiyi/VINS-Mono-Optimization/tree/master
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/152645_16cdb05d_8668676.png "屏幕截图.png")

benchmark_publisher似乎是vins-mono内部自己的功能包
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/154429_427855fe_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/152742_c0741776_8668676.png "屏幕截图.png")
是播放bag用的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/160029_52d36a9c_8668676.png "屏幕截图.png")




![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/160248_b484d234_8668676.png "屏幕截图.png")



https://blog.csdn.net/keeplearning365/article/details/108633193
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/160650_da880f2c_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/160640_0182a582_8668676.png "屏幕截图.png")

https://www.cnblogs.com/wangylblog/p/15946780.html
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/160949_5e78703a_8668676.png "屏幕截图.png")

```
maxi@maxi:~$ locate libopencv_imgproc.so.3.3
maxi@maxi:~$ locate libopencv_imgproc.so.3.2
/usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.3.2
/usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.3.2.0
maxi@maxi:~$ sudo ln -s /usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.3.2 /usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.3.3
[sudo] maxi 的密码： 
maxi@maxi:~$ locate libopencv_imgproc3.so.3.3
maxi@maxi:~$ locate libopencv_imgproc3.so.3.2
maxi@maxi:~$ sudo ln -s /usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.3.2 /usr/lib/x86_64-linux-gnu/libopencv_imgproc3.so.3.3
```
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/161403_566507ad_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/161347_38e60253_8668676.png "屏幕截图.png")
再把这个解决掉，再运行就跑起来了

```
maxi@maxi:~$ locate libopencv_core3.so.3.3
maxi@maxi:~$ locate libopencv_core3.so.3.2
maxi@maxi:~$ locate libopencv_core.so.3.2
/usr/lib/x86_64-linux-gnu/libopencv_core.so.3.2
/usr/lib/x86_64-linux-gnu/libopencv_core.so.3.2.0
maxi@maxi:~$ sudo ln -s /usr/lib/x86_64-linux-gnu/libopencv_core.so.3.2 /usr/lib/x86_64-linux-gnu/libopencv_core3.so.3.3
```


![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/161726_e420b9f4_8668676.png "屏幕截图.png")


我再用这个命令删除上面多建的一个软链接，参考：https://blog.csdn.net/bi_hu_man_wu/article/details/78163889   https://blog.csdn.net/keeplearning365/article/details/108633193
```
sudo rm -rf /usr/lib/x86_64-linux-gnu/libopencv_imgproc.so.3.3
```
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/165254_baeb82ab_8668676.png "屏幕截图.png")


```
roslaunch realsense2_camera rs_camera.launch
roslaunch line_vins_estimator maxi_d435i_line.launch
```

需要先晃动一下相机完成初始化
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/161607_23ac5a37_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/161648_e3ea0d2f_8668676.png "屏幕截图.png")

但是每次轨迹都很快飘了
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/162221_80964fc7_8668676.png "屏幕截图.png")

这是节点图
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/162538_46c42e6b_8668676.png "屏幕截图.png")

我看了下D435i彩色摄像头的内参，感觉差得没有那么大呀。那为什么飘得这么厉害，没有初始化好么
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/162839_ec5f425f_8668676.png "屏幕截图.png")

在公司发的笔记本上跑感觉有明显的延时，至少一秒以上，确实可能加上线特征后，计算量会大不少。


那我下一下EuRoC 数据集跑一下看看
https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets

http://robotics.ethz.ch/~asl-datasets/ijrr_euroc_mav_dataset/machine_hall/MH_01_easy/MH_01_easy.bag

![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/183125_c68053b0_8668676.png "屏幕截图.png")


我把蓝色的灯打开再下就很快了
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/190502_6bb2f9df_8668676.png "屏幕截图.png")


确实跑了下数据集是OK的
[图片上传中…(image-IV5XiXTnVklCW1Q3vFYL)]
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/204749_71bcc923_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/204836_1627e2a3_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/204920_305b7664_8668676.png "屏幕截图.png")
跑数据集时候的节点图
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/204636_9d38d1d8_8668676.png "屏幕截图.png")
但是总感觉不对劲，肯定什么地方没有弄好。数据集跑的通但是真实D435i跑得不好

好好分析一下终端的提示
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/205756_442ce0e0_8668676.png "屏幕截图.png")

计算残差的时候失败了
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/205851_b523e25b_8668676.png "屏幕截图.png")

跑仿真数据集的时候，偶尔有两次，但是没有我跑D435i那么频繁，每秒很多次
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/210046_725f470b_8668676.png "屏幕截图.png")

正常情况下终端只打印这些
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/210156_1c7e7ce7_8668676.png "屏幕截图.png")


算了，我暂时放弃这个了。

保存记录下我自己建的

maxi_d435i_line.launch
![输入图片说明](https://images.gitee.com/uploads/images/2022/0619/214414_c8716b97_8668676.png "屏幕截图.png")
```
<launch>
    <arg name="config_path" default = "$(find line_feature_tracker)/../config/realsense_maxi/realsense_color_config.yaml" />
	<arg name="vins_path" default = "$(find line_feature_tracker)/../config/../" />

    <node name="line_feature_tracker" pkg="line_feature_tracker" type="line_feature_tracker" output="log">
        <param name="config_file" type="string" value="$(arg config_path)" />
        <param name="vins_folder" type="string" value="$(arg vins_path)" />
    </node>

    <node name="line_vins_estimator" pkg="line_vins_estimator" type="line_vins_estimator" output="log">
       <param name="config_file" type="string" value="$(arg config_path)" />
       <param name="vins_folder" type="string" value="$(arg vins_path)" />
    </node>

    <node name="pose_graph" pkg="pose_graph" type="pose_graph" output="screen">
        <param name="config_file" type="string" value="$(arg config_path)" />
        <param name="visualization_shift_x" type="int" value="0" />
        <param name="visualization_shift_y" type="int" value="0" />
        <param name="skip_cnt" type="int" value="0" />
        <param name="skip_dis" type="double" value="0" />
    </node>

    <node name="rvizvisualisation" pkg="rviz" type="rviz" output="log" args="-d $(find line_vins_estimator)/../config/vins_rviz_config.rviz" />


</launch>
```
