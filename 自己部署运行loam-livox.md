https://gitee.com/maxibooksiyi/loam_livox
![输入图片说明](https://foruda.gitee.com/images/1662473655986266299/0cb86779_8668676.png "屏幕截图")

在自己的20220305的vins-fusion-gpu的NX镜像上一次性编译通过。就跟普通功能包一样catkin_make即可。
![输入图片说明](https://foruda.gitee.com/images/1662474089804883190/513484da_8668676.png "屏幕截图")

运行完这两个之后就起起来了，当然注意自己source

```
    roslaunch loam_livox livox.launch
    roslaunch livox_ros_driver livox_lidar.launch
```

![输入图片说明](https://foruda.gitee.com/images/1662474223838286505/e5ef345f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662474268999195222/78975bb7_8668676.png "屏幕截图")
现在的话题
![](https://foruda.gitee.com/images/1662474287075236966/ec334ee7_8668676.png "屏幕截图")
打印/tf
![输入图片说明](https://foruda.gitee.com/images/1662474327236669511/5e9f0d38_8668676.png "屏幕截图")

似乎我不能移动太快了，不然可能会丢
![输入图片说明](https://foruda.gitee.com/images/1662474559114432222/cda3c14c_8668676.png "屏幕截图")

我推着走了一些距离，发现确实/tf这里相应变化了
![输入图片说明](https://foruda.gitee.com/images/1662474608330586277/1de3e0fb_8668676.png "屏幕截图")

这样就是丢了
![输入图片说明](https://foruda.gitee.com/images/1662474694904586973/5d2a903b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1662474662826718842/b7629e09_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1662474758956968689/10873b31_8668676.png "屏幕截图")

我刚才突然把转速大一点，确实就这样了，可能是loam_livox的原因，应该不是livox的原因
![输入图片说明](https://foruda.gitee.com/images/1662474791355505061/587ec73f_8668676.png "屏幕截图")

这个号称奠定livox在SLAM中地位的算法感觉一般啊，但可能也是三年前的。