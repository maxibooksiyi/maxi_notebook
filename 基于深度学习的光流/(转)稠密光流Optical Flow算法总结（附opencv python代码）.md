看了这代码，感觉似乎可以试试。只要输入输出对应就行
但是我这发现他没有踢动对应点的跟踪结果啊。
https://www.jianshu.com/p/03f358002291
![输入图片说明](https://foruda.gitee.com/images/1675616297765814940/1435b521_8668676.png "屏幕截图")

这个函数不输出跟踪结果，可能稠密光流就是这样的，是不是得用稀疏光流？
![输入图片说明](https://foruda.gitee.com/images/1675655766597920395/e14a4ee4_8668676.png "屏幕截图")
确实我的理解是对的，我这种得用稀疏光流，稠密光流没法用。
![输入图片说明](https://foruda.gitee.com/images/1675655835394723369/6e349cbc_8668676.png "屏幕截图")
opencv的稀疏光流函数确实就是这个了
https://blog.csdn.net/RayChiu757374816/article/details/120414810
![输入图片说明](https://foruda.gitee.com/images/1675655973748880759/9fc7efb0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675666545468291587/fdad0611_8668676.png "屏幕截图")
稀疏光流看来还是得用LK啊。。
![输入图片说明](https://foruda.gitee.com/images/1675667494253253895/290e4d47_8668676.png "屏幕截图")