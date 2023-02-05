
![输入图片说明](https://foruda.gitee.com/images/1675133156626727460/9bb55dc5_8668676.png "屏幕截图")
百度了下glog正确的写法这样的，改过来，这个报错绕过去了，std::string改为cv::String，注意大小写
https://blog.csdn.net/hy13684802853/article/details/86677633
![输入图片说明](https://foruda.gitee.com/images/1675133643241613916/54ea92a0_8668676.png "屏幕截图")

再编译出现这样的报错应该是opencv链接的问题
![输入图片说明](https://foruda.gitee.com/images/1675133709432127905/560fa3f7_8668676.png "屏幕截图")

参考下面在cmakelists里面加上target_link_libraries(main ${OpenCV_LIBRARIES} ${NCNN_LIB})
![输入图片说明](https://foruda.gitee.com/images/1675133829713593782/093081bf_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675133810825141513/8aa7d437_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675133821671318490/163db14e_8668676.png "屏幕截图")

出现这么多其实就是那两个函数！！！！难道是库版本不对？
![输入图片说明](https://foruda.gitee.com/images/1675138984680553546/47aa792b_8668676.png "屏幕截图")

加-lpthread跟我加/usr/lib/x86_64-linux-gnu/libpthread.a应该意思是一样的。都是链接到这个库上，但是这两个函数没有定义。

这两个的解决方法都一样
https://blog.csdn.net/weixin_37477009/article/details/110499464
![输入图片说明](https://foruda.gitee.com/images/1675139203409782079/b7140d49_8668676.png "屏幕截图")
https://blog.csdn.net/yangxinquan123/article/details/83471318
![输入图片说明](https://foruda.gitee.com/images/1675139232046174200/b9e75867_8668676.png "屏幕截图")

那如何在cmakelists里面加呢

会不会是我CPU不是Intel导致的
https://www.codenong.com/9685377/
![输入图片说明](https://foruda.gitee.com/images/1675141173428441220/88f8d298_8668676.png "屏幕截图")



我在我自己Intel笔记本的ubuntu上编译还是那样，看来可能跟CPU没什么关系
![输入图片说明](https://foruda.gitee.com/images/1675146138310762846/4e634cc2_8668676.png "屏幕截图")

我现在怀疑是不是我ncnn编译选项不对，没有装好啊。

我再运行了一下生成的可执行文件main
![输入图片说明](https://foruda.gitee.com/images/1675158220682734774/6d3b556f_8668676.png "屏幕截图")
应该是那些文件路径不对，我把main可执行文件拷贝到根目录下再运行
![输入图片说明](https://foruda.gitee.com/images/1675158324305056588/8cd1fc1f_8668676.png "屏幕截图")

我把images文件夹和里面的图片也拷贝过来了，现在再运行./main，就会把images文件夹里的所有的图片都进行处理，并生成新的图片在main所在目录，上面有线段检测好的效果图！！！！！
![输入图片说明](https://foruda.gitee.com/images/1675159140106890520/62436df0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1675160588083698035/c879cb19_8668676.png "屏幕截图")

这是我自己找的一幅图，效果还是可以的。
![输入图片说明](https://foruda.gitee.com/images/1675164526398023944/bd283dde_8668676.png "屏幕截图")