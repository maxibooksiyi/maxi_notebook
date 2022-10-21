关于RANSAC求灭点

RANSAC似乎没有想象的那么复杂，似乎就是随机抽取啊。

RANSAC是算灭点的基本方法之一
https://blog.csdn.net/u013517182/article/details/51597756
![输入图片说明](https://foruda.gitee.com/images/1666331438249025712/f4b95819_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1666333112274149076/b30ffc7e_8668676.png "屏幕截图")


https://zhuanlan.zhihu.com/p/373024113
![输入图片说明](https://foruda.gitee.com/images/1666346193420832398/fbc8d8a8_8668676.png "屏幕截图")

再加上这句就好理解了！！！！！！！！！！！
当识别出一组结构线后，将它们从图像中剔除，然后在剩余的线特征中继续上述 4 个步骤，再次识别出另一组结构线。由此，便可以通过聚类的方式得到三组结构线及其对应的消失点。

RANSAC的关键就是随机  最大次数   距离判定。


ransac一次只能选出一组结构线，一个灭点，注意了