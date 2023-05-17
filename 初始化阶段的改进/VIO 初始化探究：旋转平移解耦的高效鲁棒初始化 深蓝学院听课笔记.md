https://www.shenlanxueyuan.com/open/course/185/lesson/169/liveToVideoPreview
由于VIO的非线性，有一个好的初始值是它稳定运行的基础
因此如何快速，准确，高效地完成VIO的初始化是一个难点

![输入图片说明](https://foruda.gitee.com/images/1683179497499995822/c98fc2db_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683179522779026549/27189dd8_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683179543148085601/8499aae4_8668676.png "屏幕截图")


加速度计不光测的运动加速度，还测了重力加速度，所以需要把这个重力加速度去掉才能得到正确的运动加速度。
需要估计重力方向，并把重力从总的加速度里面移除出去，这样才能得到真正相机的加速度
![输入图片说明](https://foruda.gitee.com/images/1683179733992833324/7c92f5f2_8668676.png "屏幕截图")

加速度有bias，起始初始值可能不是零，我们也需要进行一个有效的估计

把无人机抛到空中完成一个初始化，也需要这么一个比较强的初始化的能力

很清晰地解释了为什么需要这几个量。
![输入图片说明](https://foruda.gitee.com/images/1684328129695237079/d796d4d4_8668676.png "屏幕截图")

确实有痛点，比如你bag包放一半的时候运行vins有时候就会初始化不好直接飞了

![输入图片说明](https://foruda.gitee.com/images/1683179946864726091/fceb5231_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1683180768059577983/4ecb6367_8668676.png "屏幕截图")

看这个公式就好理解了，为什么要估计bias和重力。噪声可能没法避免就不估计了，IMU的偏置影响不大就不估计了，所以最后就只剩下估计陀螺仪的bias和重力了，为了得到准确的角速度和不包含重力的机体加速度。
![输入图片说明](https://foruda.gitee.com/images/1684334859189340852/3afdca93_8668676.png "屏幕截图")
现在对IMU的数学模型很清晰了  真实值+确定性误差+随机误差
https://www.ngui.cc/el/2967435.html?action=onClick
![输入图片说明](https://foruda.gitee.com/images/1684342611631027011/25d8ea29_8668676.png "屏幕截图")

得到重力方向另一个作用就是进行世界坐标系的对齐。
![输入图片说明](https://foruda.gitee.com/images/1683180990985346064/798aa722_8668676.png "屏幕截图")
IMU的预积分也是可以得到相对旋转关系的，预积分不光光是平移注意。
![输入图片说明](https://foruda.gitee.com/images/1683181223835358816/ffe43401_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1683181302439688069/01b34935_8668676.png "屏幕截图")

原本vins-mono是通过求解这个最小二乘来求速度 尺度 和重力的。现在你怎么去优化这个求解形式呢？
![输入图片说明](https://foruda.gitee.com/images/1684336761892068256/8288acd5_8668676.png "屏幕截图")

vins-mono还有专门的一步优化重力向量，我觉得可以加到这里来弄，曼哈顿世界的Z轴。之前在哪篇博文看到说是Vins简化了这个重力向量的优化？
我什么还要单独弄个重力的优化呢？
![输入图片说明](https://foruda.gitee.com/images/1684336849379663763/4b391405_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1684343601815412751/a4d25030_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1683182836038649245/aadb7aae_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1683182877497136130/10e799d3_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1683183177800321748/fdb88fbe_8668676.png "屏幕截图")