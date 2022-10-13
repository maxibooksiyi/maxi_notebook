我两个月前进行过一次源码安装evo，没有成功，当时按照这个教程来的
https://blog.csdn.net/YiYeZhiNian/article/details/120941694
![输入图片说明](https://foruda.gitee.com/images/1665632897451418232/a7d677c3_8668676.png "屏幕截图")
现象是这样的，这是在自己笔记本Ubuntu上
![输入图片说明](https://foruda.gitee.com/images/1665632918594498009/7cda7112_8668676.png "屏幕截图")
后来在自己笔记本Ubuntu上是二进制安装成的evo
![输入图片说明](https://foruda.gitee.com/images/1665633122636005922/e5b7e788_8668676.png "屏幕截图")

刚刚我又再公司笔记本Ubuntu上按照这个教程来源码装evo，也还是不行，现象如下
![输入图片说明](https://foruda.gitee.com/images/1665632955050066390/3ab19325_8668676.png "屏幕截图")

我换了个源码装evo教程，按照下面这个教程里面红框命令来的，更新pip我没有执行暂时不想更新，这么就就装成了，可能是要下evo的python2分支的代码
https://blog.csdn.net/qq_36417804/article/details/123899227

```
sudo apt-get install libfreetype6-dev gfortran
pip install matplotlib
pip install scipy

安装evo:  

git clone -b python2  https://github.com/MichaelGrupp/evo.git
cd evo
pip install --editable . --upgrade --no-binary evo
```

![输入图片说明](https://foruda.gitee.com/images/1665632976797305820/c68cc9d4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665633046519843170/f1cfac77_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665633059579772419/f6fb6bfd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665633070517713270/6dd7e9c1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665633178025154955/5866e89a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665633089362406944/33721f40_8668676.png "屏幕截图")


evo源码安装好是不是因为这样就可以改一些json配置文件
https://blog.csdn.net/dcq1609931832/article/details/102465071#commentBox
![输入图片说明](https://foruda.gitee.com/images/1665636283506112754/24c22333_8668676.png "屏幕截图")