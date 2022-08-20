自己部署运行ManhattanSLAM
在公司发的笔记本的ubuntu18.04上面，这个我已经之前装过ORBSLAM3了

```
git clone https://gitee.com/maxibooksiyi/ManhattanSLAM.git
```
接着运行

```
cd ManhattanSLAM
chmod +x build.sh
./build.sh
```
出现找不到 tinyply ，意料之中，之前看别人博客也是有这个问题
![输入图片说明](https://foruda.gitee.com/images/1660965939705971463/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1660966604798702719/屏幕截图.png "屏幕截图.png")
https://github.com/ddiakopoulos/tinyply
![输入图片说明](https://foruda.gitee.com/images/1660966648525776080/屏幕截图.png "屏幕截图.png")


```
git clone -b 2.3.2 https://github.com/ddiakopoulos/tinyply
```
cmakelists的第17行改为
![输入图片说明](https://foruda.gitee.com/images/1660966799919285003/屏幕截图.png "屏幕截图.png")

```
cd tinyply
 
mkdir build
 
cd build
 
cmake ..
 
make
 
sudo make install
```

![输入图片说明](https://foruda.gitee.com/images/1660966918345339347/屏幕截图.png "屏幕截图.png")

然后继续运行./build.sh

![输入图片说明](https://foruda.gitee.com/images/1660967048389074668/屏幕截图.png "屏幕截图.png")

我把build文件夹删了再重新编译

这回编译到一半似乎卡死了

这都是内存不够报的错。
![输入图片说明](https://foruda.gitee.com/images/1660967387661650461/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1660967365603265227/屏幕截图.png "屏幕截图.png")


我接着再运行了一遍./build.sh
![输入图片说明](https://foruda.gitee.com/images/1660967487481709071/屏幕截图.png "屏幕截图.png")


往上翻还是可以找到一些东西的
![输入图片说明](https://foruda.gitee.com/images/1660967646946395104/屏幕截图.png "屏幕截图.png")

这似乎是一个常见报错
https://blog.csdn.net/qq_33950926/article/details/121129028
![输入图片说明](https://foruda.gitee.com/images/1660967729872991207/屏幕截图.png "屏幕截图.png")
都是说是因为pangolin版本高了导致的
https://zhuanlan.zhihu.com/p/494294498
![输入图片说明](https://foruda.gitee.com/images/1660967883803035240/屏幕截图.png "屏幕截图.png")

确实，我看了下我之前装ORBSLAM3的记录，pangolin装的v0.6版本的，确实高了，可能需要降为0.5版本的。
![输入图片说明](https://foruda.gitee.com/images/1660967947568242737/屏幕截图.png "屏幕截图.png")

似乎ORBSLAM3也是可以用pangolin v0.5的
https://blog.csdn.net/BigHandsome2020/article/details/123458612
![输入图片说明](https://foruda.gitee.com/images/1660984413699927692/屏幕截图.png "屏幕截图.png")

首先卸载之前装的v0.6版本的pangolin,去build文件夹下运行sudo make uninstall即可
![输入图片说明](https://foruda.gitee.com/images/1660984563721778890/屏幕截图.png "屏幕截图.png")

如果是已经卸载过的，再去build文件夹运行sudo make uninstall，会提示你一些文件不存在的。
![输入图片说明](https://foruda.gitee.com/images/1660984637784369414/屏幕截图.png "屏幕截图.png")

```
git clone -b v0.5 https://gitee.com/maxibooksiyi/Pangolin.git
cd Pangolin
mkdir build
cd build 
cmake ..
make
sudo make install
```


再重新运行./build.sh似乎就剩这个报错了
![输入图片说明](https://foruda.gitee.com/images/1660985219128446778/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1660985328898606980/屏幕截图.png "屏幕截图.png")


![输入图片说明](https://foruda.gitee.com/images/1660985779344741057/屏幕截图.png "屏幕截图.png")

参照着改cmakelists，我是知己把libtinyply.so的路径改为绝对路径了，也暂时没有把tinyply移动文件夹什么的
![输入图片说明](https://foruda.gitee.com/images/1660986009371533187/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1660986065392702749/屏幕截图.png "屏幕截图.png")
这么改cmakelists之后再运行./build.sh，确实可以链接libtinyply.so了，也百分之百编译完了！！！！！当然考虑到后期方便部署可以移到manhattenSLAM的Thirdparty里
![输入图片说明](https://foruda.gitee.com/images/1660986135133215435/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1660986197327713792/屏幕截图.png "屏幕截图.png")