vins-fusion（真机跑过在无人机上飞过）
vins-fusion-gpu（真机跑过在无人机上飞过）
MSCKF（基于bag包跑的）
PL-vins（用D435i成功跑了）
cartographer（真机跑过在无人机无人车上实现过定位）
ORBSLAM3（D435i跑过，但是带IMU的初始化还有些问题）
VINS-Mono-Optimization（https://gitee.com/maxibooksiyi/VINS-Mono-Optimization ）（数据集跑通了，基于D435i可以运行起来但是很快飘了效果不好）
PL-VIO（用D435i跑成了的）

ManhattanSLAM（20220820）（基于数据包跑过，不是bag包，不基于ros）

FAST_LIO2 (20220825) 基于bag包跑的，后来也基于Livox mid40跑了(20220912)。

loam-livox (20220906) 真实基于livox跑了，在装了Vinsfusiongpu的镜像上一次性编译通过，实际跑的感觉是如果转动或者运动快了很容易丢，loam-livox就挂了不运行输出位姿了，效果一般般，没法上实机，车子可能都没法真正用，但可能是三年前的了。

VINS-RGBD-FAST（https://github.com/jianhengLiu/VINS-RGBD-FAST  基于真实的D435i跑了，效果感觉不太行似乎）


GVINS（编译通过但是还没有跑）
vins-fisheye(编译通过但是还没有跑)
LVI-SAM（编译通过但是还没有跑，在装了vins-fusion的环境下二进制安装下gstam环境就够了）
LIO-SAM（编译通过但是还没有跑，感觉激光SLAM的环境要求不高，很容易一次性编译通过）
LeGO-LOAM（编译通过但是还没有跑过，在装过LVI-SAM LIO-SAM的ubuntu上，没有额外装东西一次性编译通过）
A-LOAM（编译通过但是还没有跑过，在装过LVI-SAM LIO-SAM LeGO-LOAM的ubuntu上，没有额外装东西一次性编译通过）

总体感觉激光SLAM普遍比较好装，环境要求没有那么高，基本一次性编译通过，依赖基本是一些优化库。

SLC-VIO 部署完成了，也基于数据集跑起来了，但还存在一些小问题。

Structure-PLP-SLAM 部署完成了，基于数据集跑起来很快就挂掉了。（感觉一些个人开源的SLAM可靠性可能没有那么高）

MSC-VO 一个RGBD SLAM，结合点线特征，曼哈顿世界，部署了，也基于TUM数据集跑了，部署和ORBSLAM3部署方式一样，运行的话和manhattanSLAM的方式一样，操作步骤都是一样的，应该说跟ORBSLAM的一样。


Real-Time-PL-VIO  https://gitee.com/maxibooksiyi/Real-Time-PL-VIO/tree/master   ，在部署过vins-fusion的ubuntu上一次性编译通过，一次性运行起来，实时性OK。20221224

ov_plane  https://gitee.com/maxibooksiyi/ov_plane 带有面特征，部署完成了，也基于euroc数据集跑起来了。在部署过vins-fusion的ubuntu上一次性编译通过，一次性运行起来，实时性OK。20230604

GSLAM  https://github.com/zdzhaoyong/GSLAM https://gitee.com/maxibooksiyi/GSLAM 西工大的，部署完成，不基于ROS，跑起来了，基于euroc数据集跑的，但是QT窗口显示有些问题，这个还没有解决。20230703

SVO2.0 https://github.com/uzh-rpg/rpg_svo_pro_open  在18.04的ubuntu虚拟机上部署完了，并基于euroc 的bag包和 D435i的bag包运行起来了，效果目前看着挺OK。20230710   20230716基于真实D435i跑了，在Orin NX上部署起来了。后来在310无人机上实飞了SVO2.0的定点。


rtabmap 在Orin NX上单用D435i跑的，D435i驱动里面就有这个launch文件，稠密建图，同时也有位姿输出，可能是我第一个跑的以建图为主的SLAM，在Orin NX上没法实时跑 20230721

mono-vo https://github.com/avisingh599/mono-vo 很简单的一个视觉里程计，集团土KITTI跑过也自己基于D435i跑过，效果一般但是确实代码简单原理清晰，去年就跑过，最近又重新跑了下20230802

准备要弄的：
rp-vio
Dynamic-VINS
VINS-RGBD
GCNv2_SLAM  好像可以在无人机上实时跑