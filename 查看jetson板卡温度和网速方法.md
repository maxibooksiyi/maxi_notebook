# 查看jetson板卡温度和网速方法

## 查看板卡温度方法

终端输入```jtop```命令可以查看板卡各组件温度，如下图红框所示，如果系统没有jtop，可以按照如下命令安装jtop，参考自：https://blog.csdn.net/crazty/article/details/128214038

1.安装pip3

```
sudo apt install python3-pip
```

2.安装jtop

```
sudo -H pip3 install -U jetson-stats
```

3.运行jtop服务

```
sudo systemctl restart jetson_stats.service
```

4.重启系统

```
reboot
```

5.此时jtop已经安装在系统中，使用以下命令，启用jtop

```
jtop
```

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/ab51b15c-6964-416b-838a-878a9740945c)



## 查看板卡网速方法

终端输入```gnome-system-monitor```命令，下图红框内即可查看实时网速。


![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/7a6f34e4-10aa-445d-9082-6cb6a1e0e181)

