(副)PLS-VIO就是在PL-VIO的基础上加上结构化线特征

https://blog.csdn.net/m0_37604894/article/details/125369123
![输入图片说明](https://foruda.gitee.com/images/1660399349644654614/屏幕截图.png "屏幕截图.png")
https://arxiv.org/abs/2105.04064v1
![输入图片说明](https://foruda.gitee.com/images/1660399254718576227/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1660399369777905576/屏幕截图.png "屏幕截图.png")



这里就讲到了结构化线条和非结构化线条


结构化线条对应曼哈顿世界


结构化线条灭点
![输入图片说明](https://foruda.gitee.com/images/1660441986596830529/屏幕截图.png "屏幕截图.png")


这里似乎指出了之前贺一家的PL-VIO没有把结构线条和灭点引入进来！！！！！！！！！！！！！！！！！！！我实际跑的时候也有这种感觉，所以感觉跑出来的线比较乱。
![输入图片说明](https://foruda.gitee.com/images/1660442123262838737/屏幕截图.png "屏幕截图.png")


![输入图片说明](https://foruda.gitee.com/images/1660442236027291750/屏幕截图.png "屏幕截图.png")


![输入图片说明](https://foruda.gitee.com/images/1660447444327893884/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1660447478607859939/屏幕截图.png "屏幕截图.png")

确实和PLS-VIO是一个人，xu bo，之前本科的时候应该是在深圳大学，现在可能在武汉大学读研！！！！！！！！！！！！！这样关系就理清楚了！！！！！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1660448395813893166/屏幕截图.png "屏幕截图.png")


不对啊，似乎这个看到了PLS-VIO和之前看到的PLS-VIO不是一个东西，之前PLS-VIO，是说基于双目的点线vinsfusion，这里的似乎是结合结构线的单目vins-mono。两个都叫PLS-VIO，但是S的含义不同，一个只双目，一个指结构，应该是这样。


深圳大学的那个人的github是这个
https://github.com/why-freedom/PLSL_SLAM
![输入图片说明](https://foruda.gitee.com/images/1660449236421925838/屏幕截图.png "屏幕截图.png")
武汉大学的那个人的github是这个
https://github.com/xubogithub/Structural-and-Non-structural-line
![输入图片说明](https://foruda.gitee.com/images/1660449268359027010/屏幕截图.png "屏幕截图.png")


确实它这里的PLS-VIO的PLS是这个意思，和那个双目点线vinsfusion的PLS-VIO不是一个东西。
![输入图片说明](https://foruda.gitee.com/images/1660451577283300860/屏幕截图.png "屏幕截图.png")



![输入图片说明](https://foruda.gitee.com/images/1664246729773680340/76a50639_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1664246738479225670/865ef5c1_8668676.png "屏幕截图")


这个github里面明确说了是这个论文，说明就是对应的这个仓库！！！！
https://github.com/xubogithub/Structural-and-Non-structural-line
![输入图片说明](https://foruda.gitee.com/images/1664538304201075935/229f4cc8_8668676.png "屏幕截图")


他们写个这么基础简单版本的SLAM也可以发论文啊看来。