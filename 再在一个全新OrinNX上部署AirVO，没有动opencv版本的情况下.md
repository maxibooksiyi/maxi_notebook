再在一个全新OrinNX上部署AirVO，没有动opencv版本的情况下

从ros装起,再编译运行还挂掉那应该不是opencv版本的问题。

先装ROS
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/0bc76b4f-46ea-4bc7-a4f4-a497f981bb42)
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/cb3c7b4e-ab40-4481-88d8-fba67097065e)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/b341743d-a0c5-42c4-ae25-08642acf848a)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/31e6ce10-8460-4100-9ea4-34326c66b065)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/7a61cefb-7126-481f-9f58-ddfa4e33878e)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/326c7699-7eec-45bf-942c-90ccefac948a)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/511d8ca8-eda8-42da-99eb-fe9709af5113)

那现在ROS装好了
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/255380d9-3359-43ef-9eb2-daa3371996ea)

接着再装ceres2.0.0 g2o 20230223  是的，应该主要是这两个了
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/67f656be-c3f0-4bf8-80a5-d8c9c10782a5)

我先把jtop看下，方便看一些软件版本
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/f6026d59-5621-4223-870d-93d480a9d598)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/fa7bfed3-825f-4f73-8c16-e8176b44ecb7)

```
sudo apt-get install liblapack-dev libsuitesparse-dev libcxsparse3 libgflags-dev libgoogle-glog-dev libeigen3-dev libgtest-dev

git clone -b 2.0.0 https://github.com/ceres-solver/ceres-solver.git
cd ceres-solver/
mkdir build
cd build
cmake ..
make
sudo make install

```

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/37c6a5f0-0d73-4600-9acd-7dbcec9b0233)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/d3beed26-a6b3-40b8-aaa0-102542c6e954)

装g2o，先安装几个依赖项
```
sudo apt-get install libeigen3-dev
sudo apt-get install libspdlog-dev
sudo apt-get install libsuitesparse-dev
sudo apt-get install qtdeclarative5-dev
sudo apt-get install qt5-qmake
sudo apt-get install libqglviewer-dev-qt5
```
https://github.com/RainerKuemmerle/g2o
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/034c0ace-d922-450a-b27e-830e5edc0164)

```
git clone -b 20230223_git https://gitee.com/maxibooksiyi/g2o.git
cd g2o
mkdir build
cd build
cmake ..
make -j4
sudo make install
```
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/883bee14-a311-475f-9379-2dda8b554e5c)


然后准备装AirVO了
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/4a3b536e-ca0a-4210-8b5c-a3057086f32f)

看来这是要装下opencv_contrib啊
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/6cef2fd1-363c-414f-a573-c4a551ad7e80)

现在怎么弄呢，原始的板子带有opencv4了，我现在如何继续装opencv_contrib呢。

我发现这个ximgproc模块之前弄AirVO_ws的也报错过，好像是把opencv3卸载就解决了？现在看来估计那时这个ximgproc模块还是用的opencv3的！！！
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/a12ec50e-79de-4690-9e8a-6bc93015436a)

我把opencv4.5.4和opencv_contrib4.5.4都下下来编译一下，然后安装，我是觉得这样不管它是找到哪个opencv，版本都是一样的，这样不至于出问题吧？
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/1e8cd061-a7a0-4846-a642-6ff4146a0b41)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/25d7f633-9437-4082-aa12-eed834f60552)

在OrinNX上，没有把CPU调到最大,make -j4 ，2个小时左右编译完了，没有报错，可能这个系统原本的opencv就是4.5.4的
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/f5ec1e05-b1ec-4f7b-96dd-9e6106f1a3b8)

我还没有sudo make install时候的jtop是这样
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/eef428cd-33ba-433e-a7f1-32efad43ab99)

没想到sudo make install也很慢！！！
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/3118eda4-7f50-43cd-84a7-a89ceabe18bc)

这sudo make install的速度感觉比make还慢！！！！不等了，放着让它自己运行，我先回家了。
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/740d1f16-850e-4aaa-8cec-b234618010b3)


对，这个OrinNX的功耗我还没有开到最大。

sudo make install到百分之百居然开始报错，挺无语的
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/f8ab5829-04ca-4d0c-b1fe-7806c73af73c)

看来需要重新cmake
https://blog.csdn.net/Thinkin9/article/details/123312109
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/f3d3d6f3-8a13-4a56-b239-e61450e2cd2b)

