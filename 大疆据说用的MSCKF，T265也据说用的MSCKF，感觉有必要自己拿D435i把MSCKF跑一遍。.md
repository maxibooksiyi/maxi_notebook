大疆据说用的MSCKF魔改版，T265也据说用的MSCKF，感觉有必要自己拿D435i把MSCKF跑一遍。

google的tango也用的MSCKF
https://blog.csdn.net/sinat_16643223/article/details/118896225
![输入图片说明](https://foruda.gitee.com/images/1691982272343523711/073a3956_8668676.png "屏幕截图")

这里看到一个人写的针对MSCKF的D435i的标定参数文件
https://github.com/minxuanjun/smsckf/blob/master/config/d435i.yaml
![输入图片说明](https://foruda.gitee.com/images/1691841170050547954/3d7cf665_8668676.png "屏幕截图")


```
# The modifications of the output file from Kalibr:
# 1. For each matrix (e.g. cam0/T_cam_imu), remove the brackets and minus sign for each line. Use one pair of brackets for each matrix.
# 2. Add the T_imu_body at the end of the calibration file (usually set to identity).
cam0:
  T_cam_imu:
    [0.00741782,   -0.99988674,   0.01309531,  0.00416013,
     -0.00982635,  -0.01316792,  -0.99986502, -0.01410818,
     0.99992421,    0.00728814,  -0.00992291, -0.0311931,
     0.0,           0.0,          0.0,         1.000000000000]
  camera_model: pinhole
  distortion_coeffs: [0, 0., 0.0, 0]
  distortion_model: radtan
  intrinsics: [384.484, 384.484, 316.198, 234.772]
  resolution: [640, 480]
  timeshift_cam_imu: 0.0
  rostopic: /camera/infra1/image_rect_raw
cam1:
  T_cam_imu:
    [0.00741782,   -0.99988674,  0.01309531,   -0.04584277,
     -0.00982635,  -0.01316792,  -0.99986502,  -0.01410818,
     0.99992421,   0.00728814,   -0.00992291,  -0.0311931,
     0,   0,  0,   1.000000000000000]
  T_cn_cnm1:
    [1,   0.0,   0,  -0.0500029,
     0,     1,   0,   0,
     0,     0,   1,   0.0,
     0,     0,   0,   1.000]
  camera_model: pinhole
  distortion_coeffs: [0,  0.0, 0.0, 0]
  distortion_model: radtan
  intrinsics: [384.484, 384.484, 316.198, 234.772]
  resolution: [640, 480]
  timeshift_cam_imu: 0.0
  rostopic: /camera/infra2/image_rect_raw
T_imu_body:
  [1.0000, 0.0000, 0.0000, 0.0000,
  0.0000, 1.0000, 0.0000, 0.0000,
  0.0000, 0.0000, 1.0000, 0.0000,
  0.0000, 0.0000, 0.0000, 1.0000]
```

还有两个对应的launch文件
![输入图片说明](https://foruda.gitee.com/images/1691977973236594583/00c08e6a_8668676.png "屏幕截图")

MSCKF从代码文件上看似乎并不多啊，感觉似乎还是有信心把它看懂的...

![输入图片说明](https://foruda.gitee.com/images/1691841398164034749/692e63b5_8668676.png "屏幕截图")

高飞他们似乎也有用MSCKF
https://github.com/ZJU-FAST-Lab/Elastic-Tracker/blob/0a302a2a9cc8b733e74941fdd4af3fb449447bea/src/mapping/launch/run.launch#L14
![输入图片说明](https://foruda.gitee.com/images/1691844335702774391/f2318830_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691844362830865895/374c52dd_8668676.png "屏幕截图")


我先在我自己ubuntu笔记本电脑上跑下，git clone下来  catkin_make有这个报错，
![输入图片说明](https://foruda.gitee.com/images/1691978300662224043/79eec80e_8668676.png "屏幕截图")
我tab了一下是有这个功能包的
![输入图片说明](https://foruda.gitee.com/images/1691978404761112827/1d532cd9_8668676.png "屏幕截图")
然后再catkin_make就编译通过了
![输入图片说明](https://foruda.gitee.com/images/1691978520569004059/fde9f5a8_8668676.png "屏幕截图")


基于euroc数据集跑起来了

```
roslaunch msckf_vio msckf_vio_euroc.launch
rviz -d rviz_euroc_config.rviz    //rviz_euroc_config.rviz在功能包的rviz文件夹下
rosbag play V1_02_medium.bag
```

![输入图片说明](https://foruda.gitee.com/images/1691978788937629116/9b04ac21_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1691978988578364576/150dc1f4_8668676.png "屏幕截图")


这里可以看出订阅的双目和IMU话题
![输入图片说明](https://foruda.gitee.com/images/1691979377403536613/256dffc9_8668676.png "屏幕截图")


拿D435i的bag包跑了下感觉漂移还是挺大的
![输入图片说明](https://foruda.gitee.com/images/1691980809442282217/cc4fc2f1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691980829961037456/c64a4b80_8668676.png "屏幕截图")


难道是D435i的外参没整对？

改了下外参

```
# The modifications of the output file from Kalibr:
# 1. For each matrix (e.g. cam0/T_cam_imu), remove the brackets and minus sign for each line. Use one pair of brackets for each matrix.
# 2. Add the T_imu_body at the end of the calibration file (usually set to identity).
cam0:
  T_cam_imu:
         [  0.99997853,  0.00370658,  0.00540305, 0.00481163,
           -0.00379893,  0.99984515,  0.01718268, 0.00131067,
           -0.00533852, -0.01720283,  0.99983777, -0.02318928,
            0.        ,  0.        ,  0.        ,  1.        ]

  camera_model: pinhole
  distortion_coeffs: [0, 0., 0.0, 0]
  distortion_model: radtan
  intrinsics: [384.484, 384.484, 316.198, 234.772]
  resolution: [640, 480]
  timeshift_cam_imu: 0.0
  rostopic: /camera/infra1/image_rect_raw
cam1:
  T_cam_imu:
        [  0.99997537,  0.00380842,  0.00589581,  -0.04538906,
           -0.00390587,  0.99985449,  0.01660556,  0.0015055,
           -0.00583171, -0.01662818,  0.99984474,  -0.02298521,
            0.        ,  0.        ,  0.        ,  1.        ]


  T_cn_cnm1:
    [1,   0.0,   0,  -0.0500029,
     0,     1,   0,   0,
     0,     0,   1,   0.0,
     0,     0,   0,   1.000]
  camera_model: pinhole
  distortion_coeffs: [0,  0.0, 0.0, 0]
  distortion_model: radtan
  intrinsics: [384.484, 384.484, 316.198, 234.772]
  resolution: [640, 480]
  timeshift_cam_imu: 0.0
  rostopic: /camera/infra2/image_rect_raw
T_imu_body:
  [1.0000, 0.0000, 0.0000, 0.0000,
  0.0000, 1.0000, 0.0000, 0.0000,
  0.0000, 0.0000, 1.0000, 0.0000,
  0.0000, 0.0000, 0.0000, 1.0000]
```

还是飘得很厉害
![输入图片说明](https://foruda.gitee.com/images/1691981893775971021/3d1e68b2_8668676.png "屏幕截图")


我刚刚发现msckf_d435i.launch里面的config文件路径没改这个也改过来再跑就挺稳的了，回到起点这个误差居然是000，不知道是不是因为有回环。
就这里上次没改过来
![输入图片说明](https://foruda.gitee.com/images/1691983376622973229/4a70657d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691983185370788237/08f57c88_8668676.png "屏幕截图")

而且这个拿D435i跑MSCKF的他的config文件里面外参的坐标系和我填的是一样的，说明我的理解没错
https://blog.csdn.net/xiaoxiaoyikesu/article/details/105684652
![输入图片说明](https://foruda.gitee.com/images/1691983431607064524/a0fbd55b_8668676.png "屏幕截图")
MSCKF里面外参相当于是填标定文件里面这两个矩阵，就是cam_to_imu的外参，而vins填的是imu_to_cam的，这细节注意一下。
https://gitee.com/maxibooksiyi/vins-fusion-kalibr-file/blob/master/results-imucam-imu_stereo_20220223.txt
![输入图片说明](https://foruda.gitee.com/images/1691983484135935466/92944b5e_8668676.png "屏幕截图")


不过我想改到无人机上跑可能还得用飞控IMU

其实这两个矩阵，知道其中一个，自己也完全可以写出另一个的，不用做任何运算，就对应数字调换一下位置，所以飞基于飞控IMU的MSCKF，对应的config文件应该也是可以写出来的。
https://gitee.com/maxibooksiyi/vins-fusion-kalibr-file/blob/master/results-imucam-imu_stereo_20220223.txt
![输入图片说明](https://foruda.gitee.com/images/1691991147779890135/8b0e8179_8668676.png "屏幕截图")

在ubuntu笔记本上，用真实D435i绕办公桌走一圈，这个误差也是可以的
![输入图片说明](https://foruda.gitee.com/images/1691991819443027226/ef6c6642_8668676.png "屏幕截图")
再走一圈回到起点也OK
![输入图片说明](https://foruda.gitee.com/images/1691992035404873994/986566a8_8668676.png "屏幕截图")

用D435i的Imu的时候，往上移动z为正，往右移动x为正，往前移动y为正。
初始角度四元数是这样的
![输入图片说明](https://foruda.gitee.com/images/1691992212460780637/32e46da2_8668676.png "屏幕截图")

要么还是改为飞控imu飞吧，不然自己写个坐标系转换也麻烦。


基于飞控IMU，310上当时应该用的这个标定参数。这个imu_to_cam到cam_to_imu的变化就有些不一样了，可能因为旋转矩阵不是单位阵了。
![输入图片说明](https://foruda.gitee.com/images/1691994093779709053/e1dda8e0_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/vins-fusion-gpu-speed_opti/blob/droneyee-realtimes6002EV1.2NX-reinstall_opencv3.4.1_cv_bridge/config/maxidroneyee_realsense_d435i_fcu_imu/realsense_stereo_imu_config.yaml
![输入图片说明](https://foruda.gitee.com/images/1691994119284908465/f3982ca1_8668676.png "屏幕截图")


```
Transformation (cam0):
-----------------------
T_ci:  (imu0 to cam0): 
[[-0.03283534 -0.99910791  0.02655614  0.01950575]
 [ 0.02426146 -0.02735942 -0.9993312  -0.11565157]
 [ 0.99916626 -0.03216909  0.02513817 -0.13362688]
 [ 0.          0.          0.          1.        ]]

T_ic:  (cam0 to imu0): 
[[-0.03283534  0.02426146  0.99916626  0.13696183]
 [-0.99910791 -0.02735942 -0.03216909  0.01202553]
 [ 0.02655614 -0.9993312   0.02513817 -0.11273308]
 [ 0.          0.          0.          1.        ]]

timeshift cam0 to imu0: [s] (t_imu = t_cam + shift)
-0.0101048047252


Transformation (cam1):
-----------------------
T_ci:  (imu0 to cam1): 
[[-0.0326796  -0.99911471  0.02649215 -0.03056031]
 [ 0.02435042 -0.02729435 -0.99933081 -0.11567909]
 [ 0.99916921 -0.03201263  0.02522083 -0.13365866]
 [ 0.          0.          0.          1.        ]]

T_ic:  (cam1 to imu0): 
[[-0.0326796   0.02435042  0.99916921  0.13536575]
 [-0.99911471 -0.02729435 -0.03201263 -0.03796941]
 [ 0.02649215 -0.99933081  0.02522083 -0.11142109]
 [ 0.          0.          0.          1.        ]]

timeshift cam1 to imu0: [s] (t_imu = t_cam + shift)
-0.0100332111881

Baselines:
----------
Baseline (cam0 to cam1): 
[[ 0.99999999  0.00006791  0.00015422 -0.0500376 ]
 [-0.00006792  0.99999999  0.00008681 -0.00001459]
 [-0.00015422 -0.00008682  0.99999998 -0.00003881]
 [ 0.          0.          0.          1.        ]]
baseline norm:  0.0500376162788 [m]

```


不对，vins参数文件填的就是T_ic,T_ic是cam_to_imu，因为下标确实是倒着读的！！！！！这个注意了

所以MSCKF这里T_cam_imu倒着读应该是imu_to_cam!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!反正是和vins不一样的，那我加负号应该没有错。
![输入图片说明](https://foruda.gitee.com/images/1691995353524678480/a4496362_8668676.png "屏幕截图")

估计他们代码里面写变换矩阵T的时候就是这么写的，通过下划线的形式写角标。
https://gitee.com/maxibooksiyi/VINS-Fusion/blob/master/vins_estimator/src/factor/projection_factor.cpp
![输入图片说明](https://foruda.gitee.com/images/1691996000771537817/877e3c49_8668676.png "屏幕截图")

这么你再去看一个SLAM的标定参数文件的时候，该怎么填就清楚了，比如像SVO2.0的参数文件
https://gitee.com/maxibooksiyi/rpg_svo_pro_open/blob/master/svo_ros/param/calib/euroc_mono.yaml
![输入图片说明](https://foruda.gitee.com/images/1691996121936633055/0471968e_8668676.png "屏幕截图")


```
T_ci:  (imu0 to cam0): 
[-0.03283534, -0.99910791,  0.02655614,  0.01950575,
  0.02426146, -0.02735942, -0.9993312,  -0.11565157,
  0.99916626, -0.03216909,  0.02513817, -0.13362688,
  0.0,          0.0,          0.0,          1.0        ]

T_ci:  (imu0 to cam1): 
[-0.0326796,  -0.99911471,  0.02649215, -0.03056031,
  0.02435042, -0.02729435, -0.99933081, -0.11567909,
  0.99916921, -0.03201263,  0.02522083, -0.13365866,
  0.0,          0.0,          0.0,          1.0        ]
```


在OrinNX上部署，也是缺这个包，装就行了
![输入图片说明](https://foruda.gitee.com/images/1692000093791182998/5f462e6d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692000171955344397/f50e29eb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692000356426368837/8d6089ce_8668676.png "屏幕截图")
再catkin_make就编译完成了
![输入图片说明](https://foruda.gitee.com/images/1692000364372638666/41d94182_8668676.png "屏幕截图")


往前移动 x正向变大
往左移动 y正向变大
往上移动 z正向变大
偏航应该也是正东的
![输入图片说明](https://foruda.gitee.com/images/1692001596826971861/0f343a73_8668676.png "屏幕截图")

也就是基于飞控IMU跑MSCKF，输出的odom符合东北天坐标系

基于飞控IMU绕办公室走一圈回来，这个误差也OK。
![输入图片说明](https://foruda.gitee.com/images/1692001903417904409/e0b3e1e2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692001920183371015/854c4617_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1692002508238951526/4f9e9de4_8668676.png "屏幕截图")

在rviz开着，而且nomachine远程的情况下的CPU使用率
![输入图片说明](https://foruda.gitee.com/images/1692002555728090135/396d6f98_8668676.png "屏幕截图")
把rviz关了，只留一个终端打印位姿而且nomachine远程情况下的CPU使用率，这样还是可以的。比vinsgpu低，同样vinsgpu开着而且Nomachine远程下有百分之四十左右，CPU和GPU都开到最大。
![输入图片说明](https://foruda.gitee.com/images/1692002614342494596/4a6add7e_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692002725276653700/96f61338_8668676.png "屏幕截图")
输出的位姿频率居然是30hz，这个延时估计会小很多！！！！！
![输入图片说明](https://foruda.gitee.com/images/1692002760084044320/5629242a_8668676.png "屏幕截图")

似乎时间放长了发散了？刚才什么也没动，有可能是我中途重启飞控了，回看了下录屏，没有重启飞控。
![输入图片说明](https://foruda.gitee.com/images/1692002843855846235/5d8bb47d_8668676.png "屏幕截图")

刚才实飞了基于飞控IMU的MSCKF的定点，还行，转偏航的时候比SVO2.0要好，基本稳定。打杆收杆的时候也能及时停下来，发现不足的地方就是，最开始放在那种特征点不明显的地面是，似乎时间稍微长一点，会有些小漂移，没有动的时候，可能二三十厘米，所以我后面飞的时候是像T265一样放在一个二维码前面，那样放着就没什么漂移，初始没有动它的时候。具体后面还需要多测测，目前初步飞成了基于飞控IMU的MSCKF的定点，在310飞机上。还有我之前静态起的时候，放在桌子上，也是放久了有二十厘米左右的漂移，再做一阵子似乎就飞了，飘飞了几百米那种，而你根本没有移动无人机，MSCKF是不是有这种bug存在，静态不动它的时候，目前初步对比来看确实还是vins稳定一些相对，鲁棒性好些，在纹理相对少的时候或者猛转偏航的时候。

看来我之前的总结，一种前端改为直接法，一种后端改为滤波，都可以降低CPU使用率，降低延时。


目前OrinNX上的opencv版本是3.4.1