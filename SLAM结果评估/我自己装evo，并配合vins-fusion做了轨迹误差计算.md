![输入图片说明](https://foruda.gitee.com/images/1659869985823883101/屏幕截图.png "屏幕截图.png")

```
pip install --editable . --upgrade --no-binary evo
```

![输入图片说明](https://foruda.gitee.com/images/1659869973810485352/屏幕截图.png "屏幕截图.png")

看来源码装不太行啊，要么改二进制装算了。

用二进制下载没有问题

```
pip install evo --upgrade --no-binary evo
```

![输入图片说明](https://foruda.gitee.com/images/1659872733899044473/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1659872750613928263/屏幕截图.png "屏幕截图.png")

自己参考这篇博文对vins-fusion做的更改
https://blog.csdn.net/qq_38364548/article/details/123669506?spm=1001.2101.3001.6650.1&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-1-123669506-blog-117390327.pc_relevant_blogantidownloadv1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7Edefault-1-123669506-blog-117390327.pc_relevant_blogantidownloadv1&utm_relevant_index=2
![输入图片说明](https://foruda.gitee.com/images/1659879423355013392/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1659879376345108269/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1659879319368887262/屏幕截图.png "屏幕截图.png")

并在这里手动新建了一个data文件夹，data文件夹下面没有再新建文件了
![输入图片说明](https://foruda.gitee.com/images/1659879498415163200/屏幕截图.png "屏幕截图.png")
也是博文这里有说
![输入图片说明](https://foruda.gitee.com/images/1659879576340494577/屏幕截图.png "屏幕截图.png")

这么修改后的vins代码我上传到了gitee上，就是在vins-fusion里面新建了一个for_evo分支
https://gitee.com/maxibooksiyi/VINS-Fusion/tree/for_evo/


跑了下euroc数据集

```
roslaunch vins vins_rviz.launch
rosrun vins vins_node ~/vinsfusion_ws/src/VINS-Fusion/config/euroc/euroc_stereo_imu_config.yaml
rosbag play V1_01_easy.bag 
```

![输入图片说明](https://foruda.gitee.com/images/1659880090120508668/屏幕截图.png "屏幕截图.png")
跑完data文件夹下多了个result.csv
![输入图片说明](https://foruda.gitee.com/images/1659880104398608170/屏幕截图.png "屏幕截图.png")

data.csv在这里
![输入图片说明](https://foruda.gitee.com/images/1659880985099875415/屏幕截图.png "屏幕截图.png")

![输入图片说明](https://foruda.gitee.com/images/1659880741822384451/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1659880764097785265/屏幕截图.png "屏幕截图.png")

evo_ape tum data.tum result.csv -va --plot
![输入图片说明](https://foruda.gitee.com/images/1659880884275864013/屏幕截图.png "屏幕截图.png")

我发现了，我下的data.csv不是我跑的那个数据集的。但是后来发现我的那个V1_01_easy数据集里面没有真值的data.csv

![输入图片说明](https://foruda.gitee.com/images/1659881631885388603/屏幕截图.png "屏幕截图.png")

所以我还是换成MH_01_easy.bag这个数据集，用这个里面提供的真值的data.csv，转为data.tum,再配合vinsfusion生成的result.csv，就可以得到结果了！！！！！！
还有注意第二个命令里面第二个单次写euroc是因为我这里用的euroc数据集，别别人的命令里面是tum就无脑复制过来了,写tum是对应tum数据集。
现在跑出来了！！！！！！！

```
evo_traj euroc data.csv --save_as_tum
evo_ape euroc data.csv result.csv -va --plot
```

![输入图片说明](https://foruda.gitee.com/images/1659886041922305653/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1659886000480188329/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1659885900905915275/屏幕截图.png "屏幕截图.png")
![输入图片说明](https://foruda.gitee.com/images/1659886129657789779/屏幕截图.png "屏幕截图.png")


  需要注意的地方，注意一个数据集是两个文件，一个bag包，一个zip文件，真值(groundtruth)的data.csv在zip文件里面。
![](https://foruda.gitee.com/images/1659886532137435302/屏幕截图.png "屏幕截图.png")


https://gitee.com/maxibooksiyi/VINS-Fusion/commit/ce24a5b5c2fd051f48a29c2a03b6446289c7d76d
![输入图片说明](https://foruda.gitee.com/images/1659889156340995877/屏幕截图.png "屏幕截图.png")