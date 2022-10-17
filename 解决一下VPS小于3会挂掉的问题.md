解决一下VPS小于3会挂掉的问题
![输入图片说明](https://foruda.gitee.com/images/1666026822110741323/5dcc217b_8668676.png "屏幕截图")
它这代码看着似乎有处理，所以有时候看到就是因为两个灭点坐标相同挂掉的？

像我录的D435i包跑line_feature挂掉的时候，遇到的情况就是VPS只检测到两个，但是还是打印出了三个，第三个和第二个一模一样。这种计算估计也算不下去，真正只检测到两个的时候应该采取另一种方法我觉得。比如第三个就沿用上一次的
![输入图片说明](https://foruda.gitee.com/images/1666028662204299930/c8741fc9_8668676.png "屏幕截图")


line_feature这里的processimage函数居然是返回一个VPS
![](https://foruda.gitee.com/images/1666029548360222423/0d1726d4_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1666029671048552621/1d6e1f78_8668676.png "屏幕截图")



VPS里面存的值似乎是这样的
![输入图片说明](https://foruda.gitee.com/images/1666030187225413387/d3b1dfc8_8668676.png "屏幕截图")

Mat类型赋值是可以这么赋值的
![输入图片说明](https://foruda.gitee.com/images/1666031014603798897/a8582a93_8668676.png "屏幕截图")