
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/183037_d082a2a9_8668676.png "屏幕截图.png")

看了下他们的cmakelists，应该是没有链接opencv，于是在cmakelists里面加入opencv
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/183352_548f8330_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/183437_4ffc2b8e_8668676.png "屏幕截图.png")
然后再编译就编译通过了
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/183554_09312fc3_8668676.png "屏幕截图.png")


没跑起来似乎
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/185712_4ef1da62_8668676.png "屏幕截图.png")

发现这个报错我是遇到过的，一般是opencv打开图片或者文件的路径不对。上次遇到好像是自己跑KCF的时候对吧。
https://blog.csdn.net/jieyan_lu/article/details/67633417
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/190105_e535c615_8668676.png "屏幕截图.png")

https://blog.csdn.net/u012939880/article/details/83245731
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/191138_3ab57dc9_8668676.png "屏幕截图.png")

这么弄了还是没用
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/191812_0582ef96_8668676.png "屏幕截图.png")

https://zhuanlan.zhihu.com/p/74229421
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/192245_fb0c9045_8668676.png "屏幕截图.png")
http://cn.voidcc.com/question/p-mjlgmjyi-bmt.html
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/192505_3dd83ecf_8668676.png "屏幕截图.png")

注释掉窗口显示的那两句之后出现这样的报错
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/192801_d4fc0901_8668676.png "屏幕截图.png")



我干脆换了个仓库代码跑
https://gitee.com/maxibooksiyi/ros_mono_vo-1
编译出现过的两个报错，都依次解决了
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/195058_30bd0ebe_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/195136_b194ea97_8668676.png "屏幕截图.png")

http://wiki.ros.org/jade/Migration
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/194323_17715869_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/194257_4968764d_8668676.png "屏幕截图.png")


这个确实跑起来了，虽然效果一般。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/194729_a0dab07c_8668676.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2022/0703/200122_41884495_8668676.png "屏幕截图.png")

总体而言效果欠佳，但是这么简短的代码跑成这样也可以了，目前至少有一个可以跑通的demo了，可以进一步改进优化。现在才能感受到vins-mono的牛逼了对吧。