得到本质矩阵之后如何分解得到t和R？

这个之前没思考过，自己亲自讲了下发现自己不会。

![输入图片说明](https://foruda.gitee.com/images/1690300643655937833/280fc5f1_8668676.png "屏幕截图")
确实就是奇异值分解SVD，SVD我发现在ICP匹配里面也有用到。
![](https://foruda.gitee.com/images/1690300750084033226/8b4b0ffe_8668676.png "屏幕截图")

奇异值分解似乎用处还挺多挺广的
![输入图片说明](https://foruda.gitee.com/images/1690301989144749087/883e2ba0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1690331937232831183/dfddd7b4_8668676.png "屏幕截图")

理论+实操，这样感觉还是挺好的。

先自己一个个写一点SLAM中的小模块