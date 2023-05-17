陀螺仪的Bias如何对比谁更为准确？

这里有

所以它陀螺仪的偏置真值如何得到的？
![输入图片说明](https://foruda.gitee.com/images/1684345155994052933/fadeb83a_8668676.png "屏幕截图")

euroc官方似乎是有给IMU标定出的陀螺仪的bias的
![输入图片说明](https://foruda.gitee.com/images/1684345875299324193/006e7edb_8668676.png "屏幕截图")
vins里的配置文件似乎也是有填写陀螺仪的偏置的？
![输入图片说明](https://foruda.gitee.com/images/1684345970649987406/4fdc9df9_8668676.png "屏幕截图")

两者的差就是陀螺仪的偏置，那么视觉旋转越准确，陀螺仪偏置的估计自然就越准确了。
https://zhuanlan.zhihu.com/p/145932714
![输入图片说明](https://foruda.gitee.com/images/1684346078452962003/7ea974ac_8668676.png "屏幕截图")

贺一家说他们的这个准是因为求的旋转准，所以估计的陀螺仪的bias就准，确实是这样的。
![输入图片说明](https://foruda.gitee.com/images/1684350096542451372/d4b0df82_8668676.png "屏幕截图")