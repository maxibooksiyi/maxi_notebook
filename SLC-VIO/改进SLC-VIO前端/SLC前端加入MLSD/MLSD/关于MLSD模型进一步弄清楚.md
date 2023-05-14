关于MLSD模型训练

这段话你还是有必要看懂
![输入图片说明](https://foruda.gitee.com/images/1683340741258321524/d3709f42_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683340130412806333/e9eb3bcc_8668676.png "屏幕截图")

adam优化器
![输入图片说明](https://foruda.gitee.com/images/1683340196337405767/7f391ac8_8668676.png "屏幕截图")


非线性确实会损失一些信息
![输入图片说明](https://foruda.gitee.com/images/1683340697067135176/8367a08e_8668676.png "屏幕截图")


monileNetV2关键点两个，一个倒残差结构，一个线性层

看了两篇讲mobileNetV2的文章，似乎都是这么说的。
https://blog.csdn.net/weixin_44751294/article/details/116886660
![输入图片说明](https://foruda.gitee.com/images/1683340782607426798/a8e9488f_8668676.png "屏幕截图")
https://zhuanlan.zhihu.com/p/408866225?utm_id=0
![输入图片说明](https://foruda.gitee.com/images/1683340822274417913/852b188e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683342998176939714/2861e69b_8668676.png "屏幕截图")

https://www.zhihu.com/question/265709710/answer/2555919539
![输入图片说明](https://foruda.gitee.com/images/1683352572640633254/f6fe56db_8668676.png "屏幕截图")

反向残差的设计内存更高效（详见第5节），同时准确率略高

看来不管是反向残差还是线性层，都是为了更高的效率！！！！

原始的mobileNetV2也就是用tensorflow训练的。
https://zhuanlan.zhihu.com/p/408866225?utm_id=0
![输入图片说明](https://foruda.gitee.com/images/1683341053204966038/f2252167_8668676.png "屏幕截图")


YOLOv2的同时，计算高效是YOLOv2的二十分之一，模型大小是YOLOv2的十分之一。

![输入图片说明](https://foruda.gitee.com/images/1683344069145096662/e1e354e3_8668676.png "屏幕截图")


倒残差的意思是先升维再降维
![输入图片说明](https://foruda.gitee.com/images/1683346251480755067/b59572a6_8668676.png "屏幕截图")
所以它中间的要厚一些
![输入图片说明](https://foruda.gitee.com/images/1683346325131396715/fee0fd38_8668676.png "屏幕截图")

mobileNetV2里面就有map的概念了！！！！！所以有必要把mobileNetV2弄清楚，看MLSD才会清晰。
https://www.zhihu.com/question/265709710/answer/2555919539
![输入图片说明](https://foruda.gitee.com/images/1683346758419543933/7eea3822_8668676.png "屏幕截图")


map似乎就是指特征图，feature map
https://blog.csdn.net/MengYa_Dream/article/details/123705503
![输入图片说明](https://foruda.gitee.com/images/1683352875440171953/159144a1_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1683353046162597928/bd8c6ba4_8668676.png "屏幕截图")

其实每一层都是map
![输入图片说明](https://foruda.gitee.com/images/1683353076739568236/7b2511de_8668676.png "屏幕截图")

确实就是特征地图，最终的特征地图。
![输入图片说明](https://foruda.gitee.com/images/1683353161768123970/4b941f4d_8668676.png "屏幕截图")

确实叫特征图，拍自《深度学习 卷积神经网络技术与实践》
![输入图片说明](https://foruda.gitee.com/images/1683683100574959098/8aef8741_8668676.png "屏幕截图")

block是块的意思。
![输入图片说明](https://foruda.gitee.com/images/1683353456184012534/a17b69e6_8668676.png "屏幕截图")

其实损失函数和里面的特征图是对应的。
![输入图片说明](https://foruda.gitee.com/images/1683353591941497738/fd58b1e2_8668676.png "屏幕截图")

使用升维的原因是这个。
![输入图片说明](https://foruda.gitee.com/images/1683359638277269913/d6d9413a_8668676.png "屏幕截图")

1-14层取自mobileNetV2
![输入图片说明](https://foruda.gitee.com/images/1683360405512794614/7633bbfc_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1683360716163409509/bec0eab4_8668676.png "屏幕截图")

似乎写个网络也不难啊
![输入图片说明](https://foruda.gitee.com/images/1683360810840003795/a7bb00f6_8668676.png "屏幕截图")


我在一本讲卷积神经网络的书里面发现有讲mobileNet的
![输入图片说明](https://foruda.gitee.com/images/1683361623235236503/2c3210b2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683361629869064071/f8eb0f93_8668676.png "屏幕截图")


https://www.slideshare.net/ByungSooKo1/towards-lightweight-and-realtime-line-segment-detection
![输入图片说明](https://foruda.gitee.com/images/1683365061458850827/2caf16b5_8668676.png "屏幕截图")
从PPT可以看出MLSD用的是更改过的mobileNetV2
![输入图片说明](https://foruda.gitee.com/images/1683365374774665284/d07d4af8_8668676.png "屏幕截图")


现在清楚在MLSD中使用ImageNet[59]对MobileNetV2[35]部分的预训练权重。这句话什么意思了，迁移学习。
![输入图片说明](https://foruda.gitee.com/images/1683448683117345618/e23fff78_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683448695792153506/25851abb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683448705343061178/c6373aee_8668676.png "屏幕截图")

预训练模型就是迁移学习，那本书讲得没错。
https://blog.csdn.net/ZhangJingHuaJYO/article/details/124617277
![输入图片说明](https://foruda.gitee.com/images/1683466005995503022/60241d9b_8668676.png "屏幕截图")



神经网络训练流程
拍自《深度学习 卷积神经网络技术与实践》 P46  损失值相当于计算残差！！！！！ 再去优化！！！！
![输入图片说明](https://foruda.gitee.com/images/1683680298110558652/bec3a95f_8668676.png "屏幕截图")


https://zhuanlan.zhihu.com/p/408866225?utm_id=0
![输入图片说明](https://foruda.gitee.com/images/1684034487666895858/8e03e1bd_8668676.png "屏幕截图")

https://blog.csdn.net/qq_43307074/article/details/127516414
![输入图片说明](https://foruda.gitee.com/images/1684056605964902409/83eac2fd_8668676.png "屏幕截图")
https://zhuanlan.zhihu.com/p/385272490?utm_id=0
![输入图片说明](https://foruda.gitee.com/images/1684056674727384883/7c4e7fb2_8668676.png "屏幕截图")

使用深度可分离卷积的MobileNetV2准确率略微下降,但其计算量为使用标准卷积的网络的1/9至1/8。
https://zhuanlan.zhihu.com/p/408866225?utm_id=0
![输入图片说明](https://foruda.gitee.com/images/1684056722334726280/2f58dcee_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1684056824825904339/1d57b5e2_8668676.png "屏幕截图")
https://www.zhihu.com/question/265709710/answer/2555919539
![输入图片说明](https://foruda.gitee.com/images/1684073722454778934/56c55fa6_8668676.png "屏幕截图")


看了这个图之后，我目前可以比较好地理解 特征图和卷积神经网络了！！！！！！！！！！！！！卷积的概念清晰了！！！！
![输入图片说明](https://foruda.gitee.com/images/1684073306228601237/f54d14ec_8668676.png "屏幕截图")

那你看能不能再进一步把深度可分离的卷积也理解了，不同的卷积核，最后提取出不同的特征图出来。

https://blog.csdn.net/zml194849/article/details/117021815
![输入图片说明](https://foruda.gitee.com/images/1684074105714628575/53d1da86_8668676.png "屏幕截图")