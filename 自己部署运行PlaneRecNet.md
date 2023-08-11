自己部署运行PlaneRecNet
https://github.com/EryiXie/PlaneRecNet
![输入图片说明](https://foruda.gitee.com/images/1691647433046900613/0ce7c56d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691647619120145477/492311bb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691647831945160923/a3313ae6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691648753594653975/de885e22_8668676.png "屏幕截图")

python3 simple_inference.py --config=PlaneRecNet_101_config --trained_model=weights/PlaneRecNet_101_9_125000.pth  --image=data/example_nyu.jpg

但是运行这句出现 cuda相关的报错，这个在虚拟机里面可能就不好弄了
![输入图片说明](https://foruda.gitee.com/images/1691648813249840417/0e3e2e21_8668676.png "屏幕截图")

要么去NX上跑跑？

![输入图片说明](https://foruda.gitee.com/images/1691654855836085783/f9c0f5b4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691654863710794121/d7a04dbf_8668676.png "屏幕截图")
居然没装pytorch?
![输入图片说明](https://foruda.gitee.com/images/1691654914956116281/c386b1e3_8668676.png "屏幕截图")
可能pytorch没法二进制安装
https://blog.csdn.net/weixin_54251829/article/details/120672177
![输入图片说明](https://foruda.gitee.com/images/1691654998787017829/c1fbc4bc_8668676.png "屏幕截图")


之前没有指定python版本创建时给我默认的python2.7的，现在我重新创建一个

```
conda create -n PlaneRecNet1 python=3.8
```

![输入图片说明](https://foruda.gitee.com/images/1691719172570273235/cd3fbf09_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691719227286816629/8ad4bf9f_8668676.png "屏幕截图")

现在成缺cv2了
![输入图片说明](https://foruda.gitee.com/images/1691719479533165499/1ea08164_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691719575004697837/92c653e5_8668676.png "屏幕截图")
现在又回到说缺torch了
![输入图片说明](https://foruda.gitee.com/images/1691719588590235399/65fcf528_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1691719708184957952/d5378cfa_8668676.png "屏幕截图")

那正好可以下这两个
https://forums.developer.nvidia.com/t/pytorch-for-jetson/72048
![输入图片说明](https://foruda.gitee.com/images/1691719743807590740/9685255c_8668676.png "屏幕截图")

似乎是torch与torchvision都得装，看网上的教程
https://blog.csdn.net/hhhhhhhhhhwwwwwwwwww/article/details/128031135
![输入图片说明](https://foruda.gitee.com/images/1691719982916412738/2b894370_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1691720409154273893/8e9eea24_8668676.png "屏幕截图")

安装torchvision可以参考这里，关键是版本要确定好
![输入图片说明](https://foruda.gitee.com/images/1691721864026884349/247fb94a_8668676.png "屏幕截图")

其实Github这里有给版本对应关系
https://github.com/pytorch/vision
![输入图片说明](https://foruda.gitee.com/images/1691722155947504527/37876f11_8668676.png "屏幕截图")

那这样我的torch可以装v2.0的，torchvision装0.15版本的

torchvision的0.15版本又分好多....
![输入图片说明](https://foruda.gitee.com/images/1691722885791941201/9b379bcc_8668676.png "屏幕截图")


我把torch-2.0.0+nv23.05-cp38-cp38-linux_aarch64.whl下下来了
```
pip install torch-2.0.0+nv23.05-cp38-cp38-linux_aarch64.whl
```

![输入图片说明](https://foruda.gitee.com/images/1691723887835178691/38b432ea_8668676.png "屏幕截图")

干脆先下个最新的0.15版本的
```
git clone --branch  v0.15.2 https://github.com/pytorch/vision torchvision
cd torchvision
python setup.py install --user 
```
![输入图片说明](https://foruda.gitee.com/images/1691724498589503577/273fd5da_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691724547042975362/f3c32e35_8668676.png "屏幕截图")
https://blog.csdn.net/hhhhhhhhhhwwwwwwwwww/article/details/127261463
![输入图片说明](https://foruda.gitee.com/images/1691724540928095858/dcff709a_8668676.png "屏幕截图")

装torchvision的时间挺长的，但还是装完了
![输入图片说明](https://foruda.gitee.com/images/1691725990594258192/0f383695_8668676.png "屏幕截图")


现在再回来运行PlaneRecNet，不说缺torch，变为缺scipy了
![输入图片说明](https://foruda.gitee.com/images/1691726075527419658/eb09ab6c_8668676.png "屏幕截图")
https://blog.csdn.net/DHB1289752316/article/details/117849618
![输入图片说明](https://foruda.gitee.com/images/1691726157603217820/78aa32a1_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691726169603653937/732cf2d6_8668676.png "屏幕截图")

再运行现在说缺权重文件了
![输入图片说明](https://foruda.gitee.com/images/1691726206931537624/a824a5e7_8668676.png "屏幕截图")
权重文件好像得专门在这下
![输入图片说明](https://foruda.gitee.com/images/1691726777946019618/71cfeff5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691726790305815778/64aa1f29_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1691727172697979165/82d004ac_8668676.png "屏幕截图")

把权重文件下好然后再运行python3 simple_inference.py --config=PlaneRecNet_101_config --trained_model=weights/PlaneRecNet_101_9_125000.pth  --image=data/example_nyu.jpg
![输入图片说明](https://foruda.gitee.com/images/1691727777222457252/3460bda5_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691727809284411132/996c72a7_8668676.png "屏幕截图")
这个似乎是刚生成的结果
![输入图片说明](https://foruda.gitee.com/images/1691727831670531489/47170218_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691727885506218262/e0df870f_8668676.png "屏幕截图")
以及深度图
![输入图片说明](https://foruda.gitee.com/images/1691727921501462258/03c3bd4c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691728030990368682/1ad46446_8668676.png "屏幕截图")
原来仓库里面是没有深度图和检测结果的！！！！！看来它平面检测是建立在深度图的基础之上的？
![输入图片说明](https://foruda.gitee.com/images/1691727904606713730/2b6639c7_8668676.png "屏幕截图")

是否这种深度学习网络对图像分辨率都很敏感。
![输入图片说明](https://foruda.gitee.com/images/1691728125317760245/bbbd1345_8668676.png "屏幕截图")


看来这些基本把环境部署好，权重文件下好，就可以直接运行了，YOLO也是这样。借助于conda解决环境冲突的问题。

我自己又放了一张D435i拍的彩色图片，640*480分辨率的，文件名是image.png
![输入图片说明](https://foruda.gitee.com/images/1691732933231105441/89222491_8668676.png "屏幕截图")
运行下面命令之后

```
python3 simple_inference.py --config=PlaneRecNet_101_config --trained_model=weights/PlaneRecNet_101_9_125000.pth  --image=data/image.png
```

![输入图片说明](https://foruda.gitee.com/images/1691732979592977542/42bb05ee_8668676.png "屏幕截图")
对应文件夹里面也新增了这两张图片！！！！一个深度图一个平面分割图。这个深度图的效果还是震撼到我了的！！！！真的是太厉害了，佩服佩服，运行时间上，确实在OrinNX上，一张照片也要运行好几秒钟的样子。毕竟权重文件也有一百多M呢。
![输入图片说明](https://foruda.gitee.com/images/1691733021966785913/66b302dc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691733050613320960/354a0b7f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691733072287471259/385d3d20_8668676.png "屏幕截图")
我看了下图像分辨率是1280*720的，不是640*480的，有可能是这个影响了它平面的检测效果！！！但似乎不影响深度的检测效果。
![输入图片说明](https://foruda.gitee.com/images/1691733306494906431/b0969bc4_8668676.png "屏幕截图")

=============================================================================
PlaneRecNet环境部署运行步骤整理

因为需要CUDA,所以选择在OrinNX上运行

先装anaconda

基于anaconda创建虚拟环境

下PlaneRecNet

装环境

装pytorch torchversion

下权重文件

运行