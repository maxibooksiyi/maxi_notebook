这个前提是已经在3521的Orin NX上部署成过SVO2.0，目前直接拷贝的3521上改好了的SVO2.0的工作空间代码。

还是先运行这几个命令

```
sudo apt-get install python3-catkin-tools python3-vcstool python3-osrf-pycommon
sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 
sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev
```

注意运行 sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 这步时，实际上是什么也没有装的，因为都装过了，所以这步没有对opencv造成影响，之前3521上也是的，之前不敢在3531上直接试就是怕这些二进制安装弄乱了环境，源码装不怕。
![输入图片说明](https://foruda.gitee.com/images/1689497106298584654/7853ace5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689497159024625995/d075db5e_8668676.png "屏幕截图")

运行 sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev 这一步实际也什么都没装
![输入图片说明](https://foruda.gitee.com/images/1689497249305429316/43f22ae7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689497261924008365/af006603_8668676.png "屏幕截图")

也就是上面三行命令，实际就运行第一行命令的时候装了一些东西，装的东西有下面这些，也就是弄SVO2.0，在OrinNX上就二进制安装了这些包。
![输入图片说明](https://foruda.gitee.com/images/1689497302297852194/a7000a45_8668676.png "屏幕截图")


下面继续
按理应该是这些，但是我直接拷贝在3521上编译通过的整个工作空间了，暂时不新建工作空间了。
```
mkdir svo_ws && cd svo_ws
# see below for the reason for specifying the eigen path
catkin config --init --mkdirs --extend /opt/ros/<ROS-DISTRO> --cmake-args -DCMAKE_BUILD_TYPE=Release -DEIGEN3_INCLUDE_DIR=/usr/include/eigen3
```

然后catkin build，花了22分钟，一次性编译通过
![输入图片说明](https://foruda.gitee.com/images/1689498837915713660/18a70359_8668676.png "屏幕截图")


```
roslaunch svo_ros d435i_office_stereo.launch    //注意先source
rosbag play MH_01_easy.bag
```
然后跑了长直走廊的D435i bag包，看着OK，效果和在3521上的一样
![输入图片说明](https://foruda.gitee.com/images/1689499164670878529/e28ce844_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689499231465337972/08fd2fec_8668676.png "屏幕截图")

基于真实D435i跑
![输入图片说明](https://foruda.gitee.com/images/1689500781054050462/7074a0db_8668676.png "屏幕截图")
是因为这个挂的，但是基于D435i bag包跑是没有问题的呀，是的，换为bag包立马没有问题了
![输入图片说明](https://foruda.gitee.com/images/1689500884561683726/9867248a_8668676.png "屏幕截图")

我不发出深度图，还是有这个报错，说明不是深度图的原因，怀疑深度图是因为bag包里面没有深度图
![输入图片说明](https://foruda.gitee.com/images/1689502578614052139/89377877_8668676.png "屏幕截图")

根据报错提示找到位置了，是frame.cpp的62行，感觉没有道理出错呀，但是实际它用的图像分辨率是euroc的图像的对吧  具体的分辨率难道不应该是从yaml文件中读取的么
![输入图片说明](https://foruda.gitee.com/images/1689502920422712089/4f8f2f42_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689503066977923865/30554a89_8668676.png "屏幕截图")

一种，也可能我这个D435i发出的图像分辨率就不是640*480！！！
看了下，果然！！！！！，我感感觉这可能是为什么vinsgpu跑得不好的原因！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1689503378354909812/b9ecba4c_8668676.png "屏幕截图")

这可能就是二进制安装realsense2_camera的坑，最新的rs_camera.launch默认分辨率可能是这样了！！！
![输入图片说明](https://foruda.gitee.com/images/1689503487227930090/e11bb793_8668676.png "屏幕截图")

办公室走一圈下来，似乎也没有那么理想，但是也没有发散
![输入图片说明](https://foruda.gitee.com/images/1689503649576386620/8f108d81_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689503661998691453/f0ba8852_8668676.png "屏幕截图")

之前分辨率不对，对应相机内参不匹配，怪不得飞机飞成那样子！！！！
现在分辨率改回640*480之后，再用Vinsgpu跑，绕办公桌走一圈回来这精度就OK了！！！！归根结底是你懒得标定！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1689503892725396763/956c4e1a_8668676.png "屏幕截图")

不过我看vinscpu似乎影响得小一些,vinsgpu影响比较大，可能跟前端用GPU有关？

20230719
我怕红外光点有影响这回特地把红外遮住，走一圈下来累计误差确实不低，所以是不是有必要把SVO2.0的回环打开？
![输入图片说明](https://foruda.gitee.com/images/1689756135224061682/0565a168_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689756150787698154/c01ab5fc_8668676.png "屏幕截图")

改为飞控Imu走一圈
![输入图片说明](https://foruda.gitee.com/images/1689758233501317982/406f32aa_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689758603750333401/d4cc9378_8668676.png "屏幕截图")

试了下快速运动的时候精度还可以


改为飞控IMU之后，rivz里初始箭头的正方向和机头方向一致了！！！！移动了下/svo/pose_imu话题的位置变化符合东北天坐标系
![输入图片说明](https://foruda.gitee.com/images/1689758845274913637/e6fb4769_8668676.png "屏幕截图")

```
nvidia@nvidia-desktop:~$ rostopic info /svo/pose_imu
Type: geometry_msgs/PoseWithCovarianceStamped

Publishers: 
 * /svo (http://nvidia-desktop:38691/)

Subscribers: None


nvidia@nvidia-desktop:~$ 

```

![输入图片说明](https://foruda.gitee.com/images/1689758999624889434/e092fb61_8668676.png "屏幕截图")

对于四元数部分，我对比了下起基于飞控Imu的vinsgpu时候发出的初始位姿以及发给飞控最后mavros local_position的四元数，是一致的，按这么弄SVO2.0的定点的位姿转发程序就好写了。就像t265_to_mavros。
![输入图片说明](https://foruda.gitee.com/images/1689759469878729515/2f235449_8668676.png "屏幕截图")

https://blog.csdn.net/fana8010/article/details/24269867
![输入图片说明](https://foruda.gitee.com/images/1689761609485996767/2ba31821_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689761727510803953/dbd8fee6_8668676.png "屏幕截图")


刚才第一次实飞了基于SVO2.0的定点，基于飞控IMU的，刚开始定得还可以，后面不明原因往一个方向飘，但是它位姿也知道自己往一个方向飘。位姿还是准确的。

我怀疑是不是遥控器有个固定偏移量？

后来再飞验证了，那个一个方向漂移和SVO2.0无关，飞vinsgpu定点一样，只要遥控器往前打杆一次，无人机就会这样，除非再往后打杆一次，无人机就会停止漂移，要么做个遥控器校准。

整体感觉SVO2.0飞定点是OK的，比vinscpu好，但是从转偏航来看，可能鲁棒性没有Vins那么高，偏航转90度，SVO2.0看着似乎没那么稳定，但是单纯定点还是OK的。

但是在SVO2.0上似乎没有看到稠密建图。

虽然SVO2.0手拿着走一圈，累计误差比vins大，但是定点定得还是可以的。

再看下CPU占用率。

20230720

今天再测了一次SVO2.0转偏航的时候，确实就会造成z轴位置估计变低，我没有动油门。

但是单纯横向打杆，不转偏航，还是OK的，哪怕稍微速度快点也OK。

这也可以解释为什么你SVO2.0拿着绕办公桌走一圈回到起点z轴降低那么多了。


这个后续要不要再看看，是自己d435i标定参数的原因还是什么原因？按理SVO跑euroc数据集精度应该不低吧。


SVO2.0定点都起起来的情况下，Orin NX的CPU GPU也提到最大的情况下，CPU占用率达到百分之八十，可能和我rviz也开了的原因 nomachine也开了
![输入图片说明](https://foruda.gitee.com/images/1689844580950374815/9659b1b6_8668676.png "屏幕截图")
我把rviz关掉，CPU使用率降低到了百分之五十，这时候nomachine远程着
![](https://foruda.gitee.com/images/1689844676669515193/77019b98_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689844817786938440/dcd83f3a_8668676.png "屏幕截图")

输出位姿话题/svo/pose_imu频率是10hz 
![输入图片说明](https://foruda.gitee.com/images/1689844755711041303/7e18927d_8668676.png "屏幕截图")


我再把vinsgpu起起来，Orin NX上在cpu gpu频率最大，nomachine远程的情况下，CPU占用率都只有百分之四十多，如果没有nomachine,CPU占用率可能只要百分之三十-百分之二十多！！！！！！看来SVO2.0这点也抵不过vinsgpu了。。。
![输入图片说明](https://foruda.gitee.com/images/1689845101223916381/aecb78ca_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689845107842186471/7f847bd8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689845113780515545/f4cc0102_8668676.png "屏幕截图")



20230724
现在感觉转偏航SVO2.0表现不佳，可能有这些原因
1 没有光度标定？
2 如下面所说，直接法似乎不适合帧间位移太大的情况？需要较小视差，较低帧率，转偏航和平移相比可能视差过大了
![输入图片说明](https://foruda.gitee.com/images/1690189573121806569/04960660_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690189677943033586/e4ac0375_8668676.png "屏幕截图")

chatgpt给的回答
![输入图片说明](https://foruda.gitee.com/images/1690189828743154216/1a5ae5a0_8668676.png "屏幕截图")


相机自动调整曝光也会使得灰度不变假设不成立，转偏航估计不稳定有没有可能是这个原因？
https://www.cnblogs.com/gaoxiang12/p/5689927.html
![输入图片说明](https://foruda.gitee.com/images/1690292641891385671/07a7fbf7_8668676.png "屏幕截图")

我回看了录屏，发现，转的时候，它估计的位置上升了，实际高度没有升高，所以无人机实际就往下飞了！！！！！根本就是估计得不准了
xy都还好，主要是高度。

但是他们跑数据集应该是OK的吧？没有说转偏航出现这样的问题吧。

激光SLAM里面似乎容易出现Z轴漂移的情况。
![输入图片说明](https://foruda.gitee.com/images/1690293796927733956/78bd80bd_8668676.png "屏幕截图")


直接法似乎需要全局曝光相机，对卷帘相机不太友好
https://www.zhihu.com/question/39904950
![输入图片说明](https://foruda.gitee.com/images/1690427473317642412/9751abbf_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690427569488814757/a01b1803_8668676.png "屏幕截图")

D435i是全局曝光的
![输入图片说明](https://foruda.gitee.com/images/1690427709997258311/22c22735_8668676.png "屏幕截图")

20230801
我再逆时针旋转走一圈，绕着办公桌，这回高度变得似乎还好，不过这回变为高度变低了，之前顺时针绕着桌子转，是高度变高。
![输入图片说明](https://foruda.gitee.com/images/1690871130147845856/483e7cd3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690871164056762379/94bf19f7_8668676.png "屏幕截图")

这回我顺时针绕座子走一圈，果然高度就升高了！！！！！感觉是不是可能跟我D435i装得有点斜有关？我看了下D435i确实有点小斜。
![输入图片说明](https://foruda.gitee.com/images/1690871349487163640/1dcca384_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690871361508440290/cd85fb90_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690871378911346211/17755d52_8668676.png "屏幕截图")

感觉有可能这个有关，或者外参不太对。
直接法主要依赖图像了嘛。那我跑mono-vo也类似会不会也和这个有关？
就是累计误差造成的，不是说初始位姿不对，初始位姿不对顶多整条轨迹斜的但是最后会斜回来对吧。所以就是累计误差造成的，相机倾斜着造成每一帧都有倾斜误差。这么累计，特别在转圈的时候非常明显。这个也很好理解，往前走确实这个倾斜维度可能不会被放大。
![输入图片说明](https://foruda.gitee.com/images/1690872997243510780/cacbed55_8668676.png "屏幕截图")

好像之前不管是基于飞控IMU还是基于D435i的IMU,都会这种，转弯的时候高度变化较大。

相同情况下vins斜一点就没什么事情，它可能是会对外参做优化。或者说后端有优化会拉回来。

看来里程计这种累计误差应该是挺常见的。

我再逆时针走一圈，和第一次逆时针走一圈的偏差基本一样。
![输入图片说明](https://foruda.gitee.com/images/1690874757222223351/f54ccaf8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690874779957045739/7224db06_8668676.png "屏幕截图")

刚才又实飞了下，确实是这样的。顺时针转，飞机高度会降低，逆时针转飞机高度会升高。