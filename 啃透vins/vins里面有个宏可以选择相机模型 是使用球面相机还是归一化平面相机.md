vins里面有个宏可以选择相机模型 UNIT_SPHERE_ERROR，这个宏默认似乎是注释掉的，也就是还是用针孔相机模型。看来代码里的和论文上的不一定完全一样，之前似乎看到也是有一处代码上的和论文上的不一样。
是使用球面相机还是归一化平面相机
https://cvlife.net/detail/v_61d3187ee4b05006f9c4b3e6/3?from=term_61809f630fbb4_kdvntH&type=25&parent_pro_id=
![输入图片说明](https://foruda.gitee.com/images/1661663716624039943/f7145029_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1661663590660275548/24f9bfe4_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1661663974026390657/71acf625_8668676.png "屏幕截图")

https://www.jianshu.com/p/72dfd71e7175
![输入图片说明](https://foruda.gitee.com/images/1661664081904705385/163b3ce6_8668676.png "屏幕截图")


如果我改用鱼眼相机的话，是否就要启动这个宏了呢？

在vins-fisheye里面，这个宏定义就没有被注释掉。看来真的是的，如果用了鱼眼相机，这块需要改动。这直接影响到重投影误差的计算。
https://gitee.com/maxibooksiyi/VINS-Fisheye/blob/master/vins_estimator/src/estimator/parameters.h
![输入图片说明](https://foruda.gitee.com/images/1661664535686894324/d5e0e321_8668676.png "屏幕截图")