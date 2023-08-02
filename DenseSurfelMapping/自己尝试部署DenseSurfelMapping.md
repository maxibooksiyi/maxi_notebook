

```
git clone -b VINS-supported https://gitee.com/maxibooksiyi/DenseSurfelMapping.git
```
surfel_fusion功能包 放到一个工作空间下

catkin_make

![输入图片说明](https://foruda.gitee.com/images/1690961168243021442/7a026e80_8668676.png "屏幕截图")
https://blog.csdn.net/qq_44339029/article/details/123751466
![输入图片说明](https://foruda.gitee.com/images/1690961524313550103/5b0470ac_8668676.png "屏幕截图")

我在这里加上了一句
![输入图片说明](https://foruda.gitee.com/images/1690961697332273739/01c4ea6a_8668676.png "屏幕截图")
别人也遇到过
https://blog.csdn.net/laoyoutiaozZ/article/details/131397082
![输入图片说明](https://foruda.gitee.com/images/1690974521615831687/db4341bc_8668676.png "屏幕截图")

再catkin_make就编译通过了
![输入图片说明](https://foruda.gitee.com/images/1690961800741628188/f76849a6_8668676.png "屏幕截图")

我按照这个，先起Vins-fusion，再起DenseSurfelMapping
https://blog.csdn.net/zsy00100/article/details/126228841?spm=1001.2014.3001.5501
![输入图片说明](https://foruda.gitee.com/images/1690962621239784852/46caa9e0_8668676.png "屏幕截图")

目前好像没有真正起起来
![输入图片说明](https://foruda.gitee.com/images/1690962611823813044/719905f6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690962814316619535/fd85a700_8668676.png "屏幕截图")

我看了下surfel_fusion节点要订阅的话题，它要订阅彩色以及深度和彩色对齐的深度图！！！！但是我没有发彩色话题以及和彩色对齐的深度图话题，这可能是为什么它没有起的原因。好像还会订阅vins回环的话题么？
![输入图片说明](https://foruda.gitee.com/images/1690962756933133072/ac202cee_8668676.png "屏幕截图")

我把vins的回环打开，这个话题也有了

```
gnome-terminal --window -e 'bash -c " roslaunch realsense2_camera rs_camera_stereogray_depth_imu.launch; exec bash"' \
--tab -e 'bash -c "sleep 10; source ~/vinsfusion_ws/devel/setup.bash;roslaunch vins vins_rviz.launch; exec bash"' \
--tab -e 'bash -c "sleep 20; source ~/vinsfusion_ws/devel/setup.bash;rosrun vins vins_node ~/vinsfusion_ws/src/VINS-Fusion/config/maxidroneyee_realsense_d435i/realsense_stereo_imu_config.yaml; exec bash"' \
--tab -e 'bash -c "sleep 25; source ~/vinsfusion_ws/devel/setup.bash;rosrun loop_fusion loop_fusion_node ~/vinsfusion_ws/src/VINS-Fusion/config/maxidroneyee_realsense_d435i/realsense_stereo_imu_config.yaml; exec bash"' \
--window -e 'bash -c "sleep 30; rostopic echo /vins_estimator/odometry; exec bash"' \
```

![输入图片说明](https://foruda.gitee.com/images/1690963589829010570/a6c6c46a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690963552027206022/42750de8_8668676.png "屏幕截图")


需要D435i同时发出RGB 双目灰度  深度 深度RGB对齐图以及IMU，量太大了，两个深度图以及Imu话题没有发出来。

换为下面这个launch，双目灰度没有发出来，imu没有发出来
![输入图片说明](https://foruda.gitee.com/images/1690965868164841268/a575deb2_8668676.png "屏幕截图")

DenseSurfelMapping订阅哪些话题可以在对应启动的launch文件中改
https://blog.csdn.net/laoyoutiaozZ/article/details/131397082
![输入图片说明](https://foruda.gitee.com/images/1690966089111883632/c73eca79_8668676.png "屏幕截图")

暂时改为DenseSurfelMapping订阅灰度图和单纯的深度图，至少有图像话题可以订阅
![输入图片说明](https://foruda.gitee.com/images/1690967817089021768/3437fbdb_8668676.png "屏幕截图")
现在这节点图看着靠谱一点了
![输入图片说明](https://foruda.gitee.com/images/1690967521100833498/0637339c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690967586084909557/42401470_8668676.png "屏幕截图")

rviz也还是白的
![输入图片说明](https://foruda.gitee.com/images/1690967775953732612/091b0c67_8668676.png "屏幕截图")


会不会是我当初卸载cv_bridge的时候把一些rviz组件给卸载了。
https://blog.csdn.net/weixin_42237861/article/details/124197306
![输入图片说明](https://foruda.gitee.com/images/1690968876762433691/0b14b075_8668676.png "屏幕截图")

我把这两个apt install了
![输入图片说明](https://foruda.gitee.com/images/1690969358400161561/e1cd0fa6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690969442087733563/56a41aa0_8668676.png "屏幕截图")
再起DenseSurfelMapping爆红说找不到的rviz组件少了些，只剩下两个了
![输入图片说明](https://foruda.gitee.com/images/1690969369825837545/fa0046c7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1690969469149256012/0e9304f6_8668676.png "屏幕截图")

我干脆`sudo apt-get install ros-noetic-rviz-*`
再起，还是有这两个报红，然后rviz里面白色变为黑色但是还是没有看到东西
![输入图片说明](https://foruda.gitee.com/images/1690969626622291747/394bfb72_8668676.png "屏幕截图")

我看了下官方有提供bag包，我先用bag包跑下看看。
![输入图片说明](https://foruda.gitee.com/images/1690970557732574953/b41e89d0_8668676.png "屏幕截图")

基于他们给的bag包跑起来了
![输入图片说明](https://foruda.gitee.com/images/1690971640642182902/3c8892f6_8668676.png "屏幕截图")

有这些图像话题，其实vins没有跑起来，它录的vins的输出结果
![输入图片说明](https://foruda.gitee.com/images/1690971719368831583/11f4a468_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690971786234731781/d108b6ca_8668676.png "屏幕截图")

看来只要话题给到位了应该没什么问题，但是目前确实D435i一次性发出不了那么多话题。

基于bag包跑的时候rviz终端依旧有这两个报红，但是不影响。
![输入图片说明](https://foruda.gitee.com/images/1690972879178383805/fdc34892_8668676.png "屏幕截图")

没法基于灰度图和单纯的深度图么

这里也看到别人有rviz的缺模块的问题，但是不影响运行
https://blog.csdn.net/qq_40904854/article/details/124390629
![输入图片说明](https://foruda.gitee.com/images/1690974370769419752/468b1864_8668676.png "屏幕截图")

哪怕在之前双目灰度+深度的基础上，再加一个RGB图像都不行了。可能真的USB口传输有限。
不能灰度图+深度么？我感觉这样挺合理的呀。

应该是可以都起起来的，只是在OrinNX上可能USB口不太给力。