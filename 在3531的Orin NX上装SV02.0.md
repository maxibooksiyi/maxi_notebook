这个前提是已经在3521的Orin NX上部署成过SVO2.0，目前直接拷贝的3521上改好了的SVO2.0的工作空间代码。

还是先运行这几个命令

```
sudo apt-get install python3-catkin-tools python3-vcstool python3-osrf-pycommon
sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 
sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev
```

注意运行 sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 这步时，实际上是什么也没有装的，因为都装过了，所以这步没有对opencv造成影响，之前3521上也是的，之前不敢在3531上直接试就是怕这些二进制安装弄乱了环境，源码装不怕。
![输入图片说明](https://foruda.gitee.com/images/1689497106298584654/7853ace5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689497159024625995/d075db5e_8668676.png "屏幕截图")