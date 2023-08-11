PlaneRecNet环境部署运行步骤整理

因为需要CUDA,所以选择在OrinNX上运行

先装anaconda
先去anaconda官网下对应的sh文件，OrinNX是arm平台，对应选择红框所示的。
https://www.anaconda.com/download#downloads
![输入图片说明](https://foruda.gitee.com/images/1691733733714437457/abd7ebfd_8668676.png "屏幕截图")

下下来后把这个文件拷贝到OrinNX上，并赋予权限
```
chmod +x Anaconda*.sh
```
然后运行下面命令开始执行这个脚本安装anaconda，中途可能要你确认安装路径之类的

```
./Anaconda*.sh
```
装完后
打开一个终端运行下面命令，如果显示了 Conda 的版本号，则表示安装成功。

```
source ~/.bashrc
conda --version
```



基于anaconda创建虚拟环境

下PlaneRecNet

装环境

装pytorch torchversion

下权重文件

运行