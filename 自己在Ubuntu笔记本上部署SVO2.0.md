

```
sudo apt-get install python-catkin-tools python-vcstool
sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 
sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev
```

catkin build 一下子遇到一个，那就装xi you
![输入图片说明](https://foruda.gitee.com/images/1689084476995461700/96908109_8668676.png "屏幕截图")

装了xi you再catkin build 还是有这个问题
![输入图片说明](https://foruda.gitee.com/images/1689084876564119055/7b9207a9_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1689084987642942443/653850de_8668676.png "屏幕截图")


为什么SVO在编译的时候还要下东西呢。

把四处里面的Github地址改为Github克隆地址
![输入图片说明](https://foruda.gitee.com/images/1689262032597493954/e51b5c37_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689262086156065884/6ba60b87_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689262116664290096/bd8b5dfb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1689262144183358437/cd9ac75c_8668676.png "屏幕截图")

然后catkin build  居然还是出现了一个和Github相关的报错
![输入图片说明](https://foruda.gitee.com/images/1689262930629169322/2f337155_8668676.png "屏幕截图")

检查了下感觉地址没有错呀
![输入图片说明](https://foruda.gitee.com/images/1689263046305293129/a1606cd1_8668676.png "屏幕截图")