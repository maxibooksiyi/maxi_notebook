把MLSD写到SLC-VIO里面

我看了下EDLines和MLSD是有可替代性的，两者最后得到的线段的数据结构大体相机，都含有线段两个端点，有这就够后面的光流跟踪了。

![输入图片说明](https://foruda.gitee.com/images/1675172648585989871/a5bc06eb_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1675172660419513458/18496d3b_8668676.png "屏幕截图")

MLSD检测图片得到的线段类型返回值是放在这里的，输入参数这里
![输入图片说明](https://foruda.gitee.com/images/1675184674567767366/c4b6aaef_8668676.png "屏幕截图")

目前这样编译没有报错
![输入图片说明](https://foruda.gitee.com/images/1675219555337738825/56522d71_8668676.png "屏幕截图")

cv::Point2d和cv::Point的区别似乎就是类型不同。
![输入图片说明](https://foruda.gitee.com/images/1675219990976604185/7adf7e26_8668676.png "屏幕截图")


改完后，初次运行，报错挂掉了
![输入图片说明](https://foruda.gitee.com/images/1675237634542197650/3af9d624_8668676.png "屏幕截图")

我估计是那两个文件已经被读依次占用了，后面再读的时候就不行了。
我新建了两个文件夹还是这样
![输入图片说明](https://foruda.gitee.com/images/1675237861863581848/8e006021_8668676.png "屏幕截图")
两个文件赋予了777权限还是不行