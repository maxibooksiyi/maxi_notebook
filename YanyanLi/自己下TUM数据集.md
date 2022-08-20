根据manhattenSLAM给的链接
https://gitee.com/maxibooksiyi/ManhattanSLAM/tree/master
![输入图片说明](https://foruda.gitee.com/images/1660981230862262250/屏幕截图.png "屏幕截图.png")
https://vision.in.tum.de/data/datasets/rgbd-dataset
![输入图片说明](https://foruda.gitee.com/images/1660981216486199446/屏幕截图.png "屏幕截图.png")
https://vision.in.tum.de/data/datasets/rgbd-dataset/download
![输入图片说明](https://foruda.gitee.com/images/1660981209032190710/屏幕截图.png "屏幕截图.png")

下个RGBD数据集
下载速度似乎还可以
![输入图片说明](https://foruda.gitee.com/images/1660981369226498426/屏幕截图.png "屏幕截图.png")
解压可以看到里面有depth.txt和rgb.txt
![输入图片说明](https://foruda.gitee.com/images/1660981415183027046/屏幕截图.png "屏幕截图.png")

再看这条命令应该就明白了
```
python associate.py PATH_TO_SEQUENCE/rgb.txt PATH_TO_SEQUENCE/depth.txt > associations.txt
```
![输入图片说明](https://foruda.gitee.com/images/1660981502642178986/屏幕截图.png "屏幕截图.png")

仔细用心看这个步骤应该还是看得懂的。
![输入图片说明](https://foruda.gitee.com/images/1660981678414324203/屏幕截图.png "屏幕截图.png")