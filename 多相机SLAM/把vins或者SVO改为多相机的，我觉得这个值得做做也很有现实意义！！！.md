把vins或者SVO改为多相机的，我觉得这个值得做做也很有现实意义！！！

也是尝试复刻大疆


我记得看到一个人说SVO的多相机有Bug，自己给改了。

这样你初始化  后端部分都得改，很有意义！！！！

时钟同步 建图

https://github.com/Xie-HIT/SVO2.0
![输入图片说明](https://foruda.gitee.com/images/1692061199691321474/f02b5af8_8668676.png "屏幕截图")

https://github.com/qpc001/qpc001.github.io/blob/2c1310780b8774f8dae8ba587d64d9a0a00d21c9/2020/02/15/%E6%96%87%E7%8C%AE%E9%98%85%E8%AF%BB/SLAM%E7%BB%BC%E8%BF%B0_2020_Baichuan_Huang/index.html#L821
![输入图片说明](https://foruda.gitee.com/images/1692061032474768832/12799963_8668676.png "屏幕截图")

https://github.com/Xie-HIT/SVO2.0/blob/719fa6c589de2cbeae0d8d0e31624ca241121b2e/rpg_svo_pro_open/svo_ros/include/svo_ros/svo_factory.h#L44
![输入图片说明](https://foruda.gitee.com/images/1692061063389801749/abdb42c3_8668676.png "屏幕截图")

不光多相机，还可以多IMU
![输入图片说明](https://foruda.gitee.com/images/1692064162579985486/2d3bb0f6_8668676.png "屏幕截图")

加个相机朝下，可以解决空旷环境下的问题嘛。

github也能搜到一些   多相机SLAM再广义一点可以扩展成多机器人协同SLAM对吧。
![输入图片说明](https://foruda.gitee.com/images/1692066870512112870/0855393c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692066880463252290/73baeb59_8668676.png "屏幕截图")

要么先把多相机的SVO实现？