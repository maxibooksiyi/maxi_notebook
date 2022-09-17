自己部署运行VINS-RGBD-FAST，在ubuntu18.04上，已经装过vins fusion的环境上。opencv版本3.2.0

下下来，直接catkin_make会后面说缺少Sophus,其实readme里面已经说要装这个了，我先不装看看，看来不行，那就装下。
![输入图片说明](https://foruda.gitee.com/images/1663399598587997488/18fa4290_8668676.png "屏幕截图")


```
git clone http://github.com/strasdat/Sophus.git
cd Sophus
git checkout a621ff
```

Sophus装的时候cmake ..没问题 ,make的时候有报错
![输入图片说明](https://foruda.gitee.com/images/1663400785826965787/c07fd99a_8668676.png "屏幕截图")
我看下别人也是这么装的呀
https://blog.csdn.net/LW20211020/article/details/124204127
![输入图片说明](https://foruda.gitee.com/images/1663400656493798760/a98e2201_8668676.png "屏幕截图")

https://blog.csdn.net/weixin_35732969/article/details/88947517
![输入图片说明](https://foruda.gitee.com/images/1663400403078320913/fe8a587a_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1663400545691713166/7f9fe609_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1663400860353894020/9913230d_8668676.png "屏幕截图")
改了后make clean再make就通过了
![输入图片说明](https://foruda.gitee.com/images/1663400629054443659/3cbea21b_8668676.png "屏幕截图")

然后再sudo make install
![输入图片说明](https://foruda.gitee.com/images/1663401019444850239/c0a302d6_8668676.png "屏幕截图")

然后再去catkin_make VINS-RGBD-FAST 就完成了
![输入图片说明](https://foruda.gitee.com/images/1663401363837122834/893c87d6_8668676.png "屏幕截图")


话题都凑齐之后发出来了，刚开始没有跑起来是因为一些话题D435i没有发出来，改下launch文件发出来了。
![输入图片说明](https://foruda.gitee.com/images/1663404422642729746/e15d95ba_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663404120205331986/30b858b0_8668676.png "屏幕截图")
可能相机和IMU外参不太对很快就飘了
![输入图片说明](https://foruda.gitee.com/images/1663404178855527894/947046fe_8668676.png "屏幕截图")

我把相机IMU外参改为D435i内和RGB和IMU的外参，用的当初电子科大标定的参数，然后再移动相机就没有飘了。
而且单目IMU的RGBD vins不需要移动初始化
![输入图片说明](https://foruda.gitee.com/images/1663404838042438967/cec8ad03_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1663404679372047807/a0b15cf5_8668676.png "屏幕截图")

那么也就算了初步跑起来了这个VINS RGBD FAST了
![输入图片说明](https://foruda.gitee.com/images/1663404813978964840/124415fb_8668676.png "屏幕截图")

有时候飘了也会跳回来。可能有回环
![输入图片说明](https://foruda.gitee.com/images/1663405054645385083/5480b2d8_8668676.png "屏幕截图")


总的启动命令

```
roslaunch realsense2_camera rs_camera_temp.launch   //启动D435i，确保发出深度图对齐RGB的图像话题
roslaunch vins_estimator vins_rviz.launch
roslaunch vins_estimator realsense_vio_temp.launch
```



不过我实际拿着走一圈的效果感觉挺一般的，或者说不太行，当然没有飘，但是位置估计得也不怎么样
![输入图片说明](https://foruda.gitee.com/images/1663405942893600777/ab41de09_8668676.png "屏幕截图")
我走一圈回到起点，误差有这么大，我估计也就走个十几米。
![](https://foruda.gitee.com/images/1663405998530285864/b7db80b4_8668676.png "屏幕截图")

整个建出的RGBD图也差强人意，看来单纯学生自己写的确实不太靠得住啊，还不如用原始Vins的呢。
![输入图片说明](https://foruda.gitee.com/images/1663406048392090104/ff7dc4d2_8668676.png "屏幕截图")

感觉也就转弯的时候角度估计得准确一些，其他的位移什么的都挺一般的。当然至少没有crash掉。

真正运行一下学生写的SLAM就可以感受到vins多么优秀了。


这让我感觉靠VINS做RGBD可能不太行，怪不得那么多人弄RGBD基于ORBSLAM去改。

还是得自己亲自跑跑才有真实感受，才能决定到底用不用。