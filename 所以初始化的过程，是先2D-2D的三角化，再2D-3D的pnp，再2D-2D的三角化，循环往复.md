所以初始化的过程，是先2D-2D的三角化，再2D-3D的pnp，再2D-2D的三角化，循环往复

要么单目+IMU  要么双目  要么双目+IMU

单纯的单目没法PNP的

![输入图片说明](https://foruda.gitee.com/images/1661186310165509681/屏幕截图.png "屏幕截图.png")