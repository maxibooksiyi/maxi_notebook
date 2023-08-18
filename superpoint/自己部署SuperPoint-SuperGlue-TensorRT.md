自己部署SuperPoint-SuperGlue-TensorRT

这是他们的版本要求
![输入图片说明](https://foruda.gitee.com/images/1692252045398394758/1d96a33a_8668676.png "屏幕截图")

目前OrinNX上是有CUDA和tensorrt的，就是版本不是完全对应
![输入图片说明](https://foruda.gitee.com/images/1692252079811246638/cc34990b_8668676.png "屏幕截图")

要不自己试着编译一下，反正一些基础环境已经有了

编译和普通C++工程编译一样
![输入图片说明](https://foruda.gitee.com/images/1692252244718106455/fdfc1f87_8668676.png "屏幕截图")

找到了CUDA11.4和opencv4
![输入图片说明](https://foruda.gitee.com/images/1692252838679839223/4719a450_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692252930553285358/9b49b010_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692253213081143122/a9754ac9_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692254798117522660/c149bb6b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692254809502517752/dccdc268_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1692256091861059917/4c28cb62_8668676.png "屏幕截图")

终于运行完了，在build文件夹下生成了一张图片
![](https://foruda.gitee.com/images/1692256104203931711/344ff69b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1692256174990900285/b5c69696_8668676.png "屏幕截图")

也就是下面这个命令运行了将近50分钟....
```
./superpointglue_image  ../config/config.yaml ../weights/ ${PWD}/../image/image0.png ${PWD}/../image/image1.png
```

我再运行下

```
./superpointglue_sequence  ../config/config.yaml ../weights/ ${PWD}/../image/freiburg_sequence/ ${PWD}/../image/freiburg_sequence/match_images/
```

![输入图片说明](https://foruda.gitee.com/images/1692256282690785569/b8daf9dc_8668676.png "屏幕截图")
这回很快就运行完了，不到一分钟似乎
![输入图片说明](https://foruda.gitee.com/images/1692256320604876145/dce30592_8668676.png "屏幕截图")
输出的图片存放在这里
![输入图片说明](https://foruda.gitee.com/images/1692256389387582880/2b7cff4a_8668676.png "屏幕截图")
原本是没有这个文件夹的
https://gitee.com/maxibooksiyi/SuperPoint-SuperGlue-TensorRT/tree/feature/test/image/freiburg_sequence
![输入图片说明](https://foruda.gitee.com/images/1692256478123223852/5ae8bd2c_8668676.png "屏幕截图")

最后运行```./superpointglue_multithread```命令显示这个，似乎是多线程运行的superpointglue？
![](https://foruda.gitee.com/images/1692256539103367016/ed8fcf66_8668676.png "屏幕截图")

不过第一个命令还是把我吓到了，运行了那么长的时间