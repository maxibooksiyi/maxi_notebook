所以初始化的过程，是先2D-2D的三角化，再2D-3D的pnp，再2D-2D的三角化，循环往复

要么单目+IMU  要么双目  要么双目+IMU

我感觉初始化的时候，要么得有双目，要么得有IMU，不然没法完成初始化，或者说初始几帧的位姿估计。

单纯的单目没法PNP的

![输入图片说明](https://foruda.gitee.com/images/1661186310165509681/屏幕截图.png "屏幕截图.png")


https://blog.csdn.net/tmfighting/article/details/125350294
![输入图片说明](https://foruda.gitee.com/images/1661186981105358701/屏幕截图.png "屏幕截图.png")


单目SLAM初始化中的pnp是指相对尺度下的pnp
![输入图片说明](https://foruda.gitee.com/images/1661186913837066784/屏幕截图.png "屏幕截图.png")

感觉后面跟IMU对齐的时候才能恢复出真实尺度，这可能才是初始化的真正意义。


看到没有，在进行和IMU对齐的时候有尺度缩放
https://blog.csdn.net/tmfighting/article/details/125350294
![输入图片说明](https://foruda.gitee.com/images/1661187326944222318/屏幕截图.png "屏幕截图.png")


![输入图片说明](https://foruda.gitee.com/images/1661187460283623393/屏幕截图.png "屏幕截图.png")