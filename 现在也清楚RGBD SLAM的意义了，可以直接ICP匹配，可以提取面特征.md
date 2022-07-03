现在也清楚RGBD SLAM的意义了，可以直接ICP匹配，可以提取面特征

提取到的特征点可以直接就知道特征点的3D位置了。因为RGBD是深度和RGB对齐的。

前端里的三种 2D-2D 2D-3D 3D-3D   里面的3D-3D就只有RGBD可以用了对吧。之前你的还没有很好理解为什么会有RGBDSLAM


ORBSLAM也支持RGBD，佩服佩服。

拍自《视觉SLAM十四讲》P199
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/211101_7c3a4f32_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/213551_9fff59d4_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/213607_f5d82c01_8668676.png "屏幕截图.png")