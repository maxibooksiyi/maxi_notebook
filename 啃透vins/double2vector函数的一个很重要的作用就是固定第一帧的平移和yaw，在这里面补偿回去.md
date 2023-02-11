double2vector函数的一个很重要的作用就是固定第一帧的平移和yaw，在这里面补偿回去

不然在优化过程中第一帧位姿可能在飘，移动。

计算机视觉life的vins课程的视觉残差雅可比推导那一节
https://appafc4omci9700.h5.xiaoeknow.com/p/course/video/v_61d3187ee4b05006f9c4b3e6?product_id=term_61809f630fbb4_kdvntH
![输入图片说明](https://foruda.gitee.com/images/1676121504426368551/a3a1a885_8668676.png "屏幕截图")