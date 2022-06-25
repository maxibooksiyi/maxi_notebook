我在我公司发的笔记本的Ubuntu18.04上部署，这个Ubuntu上之前已经装过vins-fusion了
所以我直接跳到这步运行，一次性编译通过
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/174740_2d8698ad_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/174700_3d8611db_8668676.png "屏幕截图.png")

这个也跑起来了
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/175147_ac63a5e5_8668676.png "屏幕截图.png")



它这订阅的话题名称似乎是死的，所以我把D435i的话题名称改为它对应订阅的，这么来跑
```
rosrun topic_tools throttle messages /camera/imu 200.0 /imu0
rosrun topic_tools throttle messages /camera/color/image_raw 30 /cam0/image_raw
```

```
roslaunch plvio_estimator euroc_fix_extrinsic.launch
```

![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/184336_a7477a1a_8668676.png "屏幕截图.png")

跑了作者自己提供的bag包
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/185949_0e9b0d34_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/185749_26ac157b_8668676.png "屏幕截图.png")

搜了下是有人在D435i上跑成PL-VIO的
https://blog.csdn.net/weixin_48135525/article/details/117571805
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/190133_bc655cc4_8668676.png "屏幕截图.png")


初步跑成了基于D435i的 PL-VIO ，之前没跑成是因为参考错了launch文件，应该参考euroc_fix_extrinsic.launch，而不是euroc_fix_offline.launch ，导致启动的时候说订阅不到imu和image话题
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/210327_73514ec4_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/210523_eff5a705_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/210532_4ea88a05_8668676.png "屏幕截图.png")

是可以不飘的
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/210732_03d47d71_8668676.png "屏幕截图.png")

我刚才真的拿着D435i走了一圈，效果还可以！！！！
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/211426_eba603a7_8668676.png "屏幕截图.png")
放回到原点后偏的也还好
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/211526_31626e9b_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0625/211618_1a9ae38b_8668676.png "屏幕截图.png")