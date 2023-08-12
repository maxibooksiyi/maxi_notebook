自己在笔记本ubuntu上装ncnn，一次性编译通过了
![输入图片说明](https://foruda.gitee.com/images/1675090943824460158/3f15cd21_8668676.png "屏幕截图")

我就直接按照这个教程来的，装好一些依赖包之后，按照普通C++工程的方式去编译就可以了。（虽然git仓库都官方给的安装教程，但是说得凌乱不清，我干脆百度去了）
https://blog.csdn.net/u010087338/article/details/126223494
![](https://foruda.gitee.com/images/1675090978855486943/9055db44_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691819987448919416/0857770a_8668676.png "屏幕截图")

最后sudo make install,文件都没有拷贝到系统目录下，这样不用担心有影响。
![输入图片说明](https://foruda.gitee.com/images/1675091066367705459/84e03da8_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1675156395125812600/47db4591_8668676.png "屏幕截图")
https://www.dnjc.cc/m/107123.html
![输入图片说明](https://foruda.gitee.com/images/1675156213248603254/36dfd6cf_8668676.png "屏幕截图")

我再改为这样就编译通过了！！！！！！！！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1675156381644945038/cf10d74c_8668676.png "屏幕截图")