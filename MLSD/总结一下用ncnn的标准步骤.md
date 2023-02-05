都要读取模型文件

都有图像输入，先定义一个in
https://gitee.com/maxibooksiyi/mlsd_cpp_someone/blob/maxitest/MLSD.cpp#
![输入图片说明](https://foruda.gitee.com/images/1675394403479443835/584a09e5_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/ncnn/blob/master/examples/simplepose.cpp
![输入图片说明](https://foruda.gitee.com/images/1675394432179468610/277488d3_8668676.png "屏幕截图")

要定义一个Extractor,out是从Extractor输出出来的
https://gitee.com/maxibooksiyi/mlsd_cpp_someone/blob/maxitest/MLSD.cpp#
![输入图片说明](https://foruda.gitee.com/images/1675394628209550783/4f0b3223_8668676.png "屏幕截图")
https://gitee.com/maxibooksiyi/ncnn/blob/master/examples/simplepose.cpp
![输入图片说明](https://foruda.gitee.com/images/1675394654314840669/e8107af8_8668676.png "屏幕截图")

然后会有一个out
https://gitee.com/maxibooksiyi/ncnn/blob/master/examples/simplepose.cpp
![输入图片说明](https://foruda.gitee.com/images/1675394507033931599/661969cd_8668676.png "屏幕截图")


所以用ncnn核心就那么几句！！！！！！并不复杂，还挺快的。
输入 提取 输出
输入一般是一张图片嘛，输出也是Mat定义的矩阵类型。

看官方wiki也是这么用的，确实就是这样，不难。
https://github.com/Tencent/ncnn/wiki/
![输入图片说明](https://foruda.gitee.com/images/1675395323261983125/532493d2_8668676.png "屏幕截图")