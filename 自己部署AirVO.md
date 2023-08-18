自己部署AirVO
![输入图片说明](https://foruda.gitee.com/images/1692252079811246638/cc34990b_8668676.png "屏幕截图")

刚才在OrinNX上部署了SuperPoint-SuperGlue-TensorRT，现在想把AirVO也接着部署一下
OrinNX上已经自带了CUDA opencv4 tensorrt这些

看这个依赖，我估计g2o还需要单独装下
![输入图片说明](https://foruda.gitee.com/images/1692256909685261355/2d6bb9ae_8668676.png "屏幕截图")

感觉应该是普通的C++工程的部署命令
![](https://foruda.gitee.com/images/1692257028230508501/7341c605_8668676.png "屏幕截图")
```
git clone -b 20230223_git https://gitee.com/maxibooksiyi/g2o.git
cd g2o
mkdir build
cd build
cmake ..
make
sudo make install
```
在OrinNX上g2o编译了差不多一个小时，跟ceres一个个性...
![](https://foruda.gitee.com/images/1692260444957322402/4065d268_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692260600689742780/fe58c633_8668676.png "屏幕截图")


然后我准备开始catkin_make AirVO
![输入图片说明](https://foruda.gitee.com/images/1692260860709937520/dd16c091_8668676.png "屏幕截图")

pip install empty
![输入图片说明](https://foruda.gitee.com/images/1692261006573458805/6cdc6b51_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692260999481997374/941c2ece_8668676.png "屏幕截图")

再catkin_make
![输入图片说明](https://foruda.gitee.com/images/1692261081947382243/8c57ccc7_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692261271982760223/f4d9dabe_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692261370123046676/04554fd9_8668676.png "屏幕截图")

原来是python版本的问题
https://blog.csdn.net/weixin_41639378/article/details/126411448
![输入图片说明](https://foruda.gitee.com/images/1692262172996029538/147a6243_8668676.png "屏幕截图")

那我干脆用anaconda专门建个python3.8的吧

```
conda create -n AirVO python=3.8
conda activate AirVO
```
![输入图片说明](https://foruda.gitee.com/images/1692262440391676640/772364f9_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692262494125910204/817344e5_8668676.png "屏幕截图")

然后再catkin_make
![输入图片说明](https://foruda.gitee.com/images/1692262620485800803/43f1e19d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692262638226981364/414fe574_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692262673358115445/82f9eb40_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692262704932033670/d2d1362d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692262773766306237/c638e5ba_8668676.png "屏幕截图")

报错和这个差不多
https://github.com/sair-lab/AirVO/issues/50
![输入图片说明](https://foruda.gitee.com/images/1692265022477053133/b7b7d287_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1692267691109955351/3c4cdf17_8668676.png "屏幕截图")

我发现我装g2o一些依赖项没有先装，虽然最后编译没有问题
![输入图片说明](https://foruda.gitee.com/images/1692267506158118636/5b4c82f7_8668676.png "屏幕截图")
我先把g2o卸载了，我发现sudo make uninstall还不行
![输入图片说明](https://foruda.gitee.com/images/1692267539307825742/f923c9b9_8668676.png "屏幕截图")
https://betheme.net/xiaochengxu/2268.html?action=onClick
![输入图片说明](https://foruda.gitee.com/images/1692267461231005303/ccd74bfc_8668676.png "屏幕截图")
http://t.zoukankan.com/long5683-p-12283517.html
![输入图片说明](https://foruda.gitee.com/images/1692267727537579920/35398de3_8668676.png "屏幕截图")

装了那些之后我再make，中途出现报错

搜了下似乎是因为anaconda的问题
![输入图片说明](https://foruda.gitee.com/images/1692268466406328841/4ee7f496_8668676.png "屏幕截图")
https://blog.csdn.net/qq_42946643/article/details/129060321
![输入图片说明](https://foruda.gitee.com/images/1692268683285006709/e866b9b6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692268659950218925/110e51c5_8668676.png "屏幕截图")
https://blog.51cto.com/u_9453611/5568517
![输入图片说明](https://foruda.gitee.com/images/1692269426566768804/8d03757d_8668676.png "屏幕截图")

20230818 今天重新在没装anaconda的OrinNX上弄弄下面这是g2o的cmake ..后的终端
![输入图片说明](https://foruda.gitee.com/images/1692325998813720116/97a08c04_8668676.png "屏幕截图")

g2o的依赖都二进制安装的情况下，在没装anaconda的OrinNX上make完没有报错
![输入图片说明](https://foruda.gitee.com/images/1692326973128180753/64e6c999_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692327049134821887/bf0ee9dc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692327063372410566/50df4daf_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692327184130076069/289ce2b5_8668676.png "屏幕截图")

然后catkin_make，这回没有出现python缺包的情况，看来之前出现python缺包可能是anaconda的原因？
![输入图片说明](https://foruda.gitee.com/images/1692327231731931940/e88eb4cc_8668676.png "屏幕截图")
弄来弄去还是g2o的问题
https://blog.csdn.net/p942005405/article/details/124601503
![输入图片说明](https://foruda.gitee.com/images/1692327331395697188/be5286ca_8668676.png "屏幕截图")
https://blog.csdn.net/WingEternal/article/details/121898571
![输入图片说明](https://foruda.gitee.com/images/1692327375851660133/81855ff5_8668676.png "屏幕截图")
会不会是ceres的版本和g2o的版本不匹配，对，应该是的，我ceres应该是装的1.14的。
![输入图片说明](https://foruda.gitee.com/images/1692327725518205811/6c6c917c_8668676.png "屏幕截图")
我用sudo make uninstall把之前的ceres给卸载了
![输入图片说明](https://foruda.gitee.com/images/1692327786216199525/99b811d8_8668676.png "屏幕截图")

再装ceres2.0.0
![输入图片说明](https://foruda.gitee.com/images/1692329477107617092/66caff5e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692329514730832493/9bef6cb4_8668676.png "屏幕截图")

再catkin_make AirVO
编译进度到百分之七十多了，出现了这个报错
![输入图片说明](https://foruda.gitee.com/images/1692329682487231277/89a96239_8668676.png "屏幕截图")

看到别人也有这方面的报错
https://github.com/sair-lab/AirVO/issues/43
![输入图片说明](https://foruda.gitee.com/images/1692329853122500486/626a7346_8668676.png "屏幕截图")

有没有可能是opencv3的原因，虽然我看它找到了opencv4但是我的cv_bridge链接的opencv3....

我把源码编译安装的cv_bridge的devel文件夹删掉了，现在roscd找到的是二进制安装的cv_bridge，链接opencv3的源码编译安装的c_bridge找不到了，我再重新编译AirVO看看
![输入图片说明](https://foruda.gitee.com/images/1692330789043550939/7f10c0c0_8668676.png "屏幕截图")
这样AirVO就catkin_make完了！！！！！
![输入图片说明](https://foruda.gitee.com/images/1692331075740818075/86883c6f_8668676.png "屏幕截图")

我运行了下 roslaunch air_vo euroc.launch 有报错
![输入图片说明](https://foruda.gitee.com/images/1692331375179998912/d2bb5aa5_8668676.png "屏幕截图")

https://blog.csdn.net/qq_39779233/article/details/128335576
![输入图片说明](https://foruda.gitee.com/images/1692331500920255018/69c26f81_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692331491405171808/8716c56a_8668676.png "屏幕截图")

怪不得之前看到有的g2o的安装教程里面有这个sudo ldconfig命令
https://blog.csdn.net/weixin_66001915/article/details/131127507
![输入图片说明](https://foruda.gitee.com/images/1692331577975326225/9245438b_8668676.png "屏幕截图")


它这似乎不是订阅的ros话题？
![输入图片说明](https://foruda.gitee.com/images/1692331651639593537/ac31f855_8668676.png "屏幕截图")

这个感觉和运行SuperPoint-SuperGlue-TensorRT时一样
![输入图片说明](https://foruda.gitee.com/images/1692331721427759517/73759f08_8668676.png "屏幕截图")

我发现有euroc_ros.launch 起这个有报红
![输入图片说明](https://foruda.gitee.com/images/1692331847880473320/d3469406_8668676.png "屏幕截图")

我先用直接读取图片的方式跑一下吧，这里路径需要改为对应的数据集的图片路径
![](https://foruda.gitee.com/images/1692332359736931781/9c52a726_8668676.png "屏幕截图")

这回找到数据集图片了了，但是起euroc.launch报红挂掉了还是
![输入图片说明](https://foruda.gitee.com/images/1692332449549052662/64393819_8668676.png "屏幕截图")
这里说是cv_bridge的问题
https://github.com/sair-lab/AirVO/issues/67
![输入图片说明](https://foruda.gitee.com/images/1692332594287124822/13c83d98_8668676.png "屏幕截图")


我把opencv3.4.1卸载掉，就build文件夹下sudo make uninstall
![](https://foruda.gitee.com/images/1692337440710274762/250efd76_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692337601698675357/8333b823_8668676.png "屏幕截图")
再起还是这么挂了
![输入图片说明](https://foruda.gitee.com/images/1692337577570396817/786b086a_8668676.png "屏幕截图")
是不是我opencv4不是CUDA版本的？

如果不报错的话下一步应该是这个，难道是这一步报错了？不过这个Building确实需要花比较长的时间
![输入图片说明](https://foruda.gitee.com/images/1692338047830013315/60527c9f_8668676.png "屏幕截图")

感觉可能不是opencv的原因，我挂的位置和那个人的不太一样。会不会是NX算力太弱了？
我如果起euroc_ros.launch，那报错位置就是一样的
![输入图片说明](https://foruda.gitee.com/images/1692339978346780407/28cbf087_8668676.png "屏幕截图")

https://github.com/sair-lab/AirVO/issues/63
![输入图片说明](https://foruda.gitee.com/images/1692340264744820692/75e0372e_8668676.png "屏幕截图")

按照上面说的把这个改了再起也没有报错提示
![输入图片说明](https://foruda.gitee.com/images/1692340446565442322/ddbda02f_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692340457386708438/1d2792e9_8668676.png "屏幕截图")

我去提交issue了，看看大佬能不能来解答一下
https://github.com/sair-lab/AirVO/issues/79
![输入图片说明](https://foruda.gitee.com/images/1692343624774002997/e27829c8_8668676.png "屏幕截图")