https://blog.csdn.net/qq_43307074/article/details/128011842

![输入图片说明](https://foruda.gitee.com/images/1691590084836024592/836ca869_8668676.png "屏幕截图")
碰到磁盘空间不够。
![输入图片说明](https://foruda.gitee.com/images/1691590858258663370/f22a21d8_8668676.png "屏幕截图")


虽然看到了这个，但是我还是想在OrinNX上试一下
![输入图片说明](https://foruda.gitee.com/images/1691736045566932491/7c9ce7eb_8668676.png "屏幕截图")

```
conda create -n MSVNet python=3.8
conda activate MVSNet
```

![输入图片说明](https://foruda.gitee.com/images/1691736189373136780/f49b25e4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691736198284213715/78b9fd76_8668676.png "屏幕截图")

装pythorch

```
pip install torch-2.0.0+nv23.05-cp38-cp38-linux_aarch64.whl
```

![输入图片说明](https://foruda.gitee.com/images/1691736475500194361/e0052d65_8668676.png "屏幕截图")
既然说缺numpy我再pip install numpy
![输入图片说明](https://foruda.gitee.com/images/1691736530028917510/52f05707_8668676.png "屏幕截图")

可能torchvision在这个OrinNX上装过一次了，所以这次在一个新的虚拟环境下装很快就装完了。
```
git clone --branch  v0.15.2 https://github.com/pytorch/vision torchvision
cd torchvision
python setup.py install --user 
```

![输入图片说明](https://foruda.gitee.com/images/1691736591020591411/fd4cb3ec_8668676.png "屏幕截图")