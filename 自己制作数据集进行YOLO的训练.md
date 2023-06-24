自己制作数据集进行YOLO的训练

可以参考这个教程
https://mp.weixin.qq.com/s/iePS37myVd5ATYMANHe6UQ
![输入图片说明](https://foruda.gitee.com/images/1687570419005469722/1e9660a9_8668676.png "屏幕截图")

https://blog.csdn.net/qq_52859223/article/details/123701798

可以看到都是有一个标注软件的

这让我想起，那些检测线段的，检测平面的，是不是也需要大量的标注，有专门的标注软件么。

这个数据集是不是仿真场景下好弄点，各个视角大量截图。

图片的分辨率要求一样么。应该不用

https://blog.csdn.net/fjlaym/article/details/123992962


是可以在train.py里面设置选择CPU还是GPU训练的
https://blog.csdn.net/fjlaym/article/details/124036920
![输入图片说明](https://foruda.gitee.com/images/1687572900306899444/6dd3c8b5_8668676.png "屏幕截图")

试了下pip install labelimg，似乎出了点问题
![输入图片说明](https://foruda.gitee.com/images/1687574652757120758/d9d12d85_8668676.png "屏幕截图")


我搜了下，似乎ubuntu下安装labelimg和windows下的不一样，不能直接pip install
https://blog.csdn.net/threestooegs/article/details/123422665
![输入图片说明](https://foruda.gitee.com/images/1687574927711230731/a315807f_8668676.png "屏幕截图")
https://zhuanlan.zhihu.com/p/572155709
![输入图片说明](https://foruda.gitee.com/images/1687578130624000861/88dbc4be_8668676.png "屏幕截图")

在python3.10下装labelimg还有这样的问题
![输入图片说明](https://foruda.gitee.com/images/1687578017364861736/f9a03922_8668676.png "屏幕截图")

我用conda创建了个python3.7的环境，把lebalimg的依赖装完并且运行起来了。
![输入图片说明](https://foruda.gitee.com/images/1687579556886195883/9b737eb3_8668676.png "屏幕截图")

这里可以选择成YOLO
![输入图片说明](https://foruda.gitee.com/images/1687579674816485866/791a3997_8668676.png "屏幕截图")

我试着标了一个文件，就在对应的save文件夹里面生成了一个xml文件
![输入图片说明](https://foruda.gitee.com/images/1687593403065069457/3494c9c4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1687593452296824894/3fc7cc10_8668676.png "屏幕截图")
要生成txt需要这里选择成yolo
https://blog.csdn.net/qq_52859223/article/details/123701798
![输入图片说明](https://foruda.gitee.com/images/1687593526682802174/abd6e6d5_8668676.png "屏幕截图")

这么改后再标注就有两个txt文件了
![输入图片说明](https://foruda.gitee.com/images/1687593640322003954/334eae11_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1687593616413927853/6a00d429_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1687593682016524686/44f50a1e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1687593697905150362/842b7ead_8668676.png "屏幕截图")