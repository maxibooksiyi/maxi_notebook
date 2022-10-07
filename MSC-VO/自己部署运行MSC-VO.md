
用ORBSLAM3的编译方法编译完了，因为看着像是基于ORBSLAM改的
一次性编译完了，当然我这个系统之前装过ORBSLAM3了的

```
chmod +x build.sh
./build.sh
```

![输入图片说明](https://foruda.gitee.com/images/1665142088968388608/3c80c882_8668676.png "屏幕截图")


用法感觉和manhattanSLAM差不多
![输入图片说明](https://foruda.gitee.com/images/1665142492179042502/e5ac3023_8668676.png "屏幕截图")

这里明确说了MSC-VO就是基于ORBSLAM2改的
![输入图片说明](https://foruda.gitee.com/images/1665143230035085727/68fd7db9_8668676.png "屏幕截图")

跑成了！！！！！！！！！！！！！！！！总算跑成一个带有结构线的SLAM了！！！！！！！单纯的，除开manhattan

```
./Examples/RGB-D/rgbd_tum Vocabulary/ORBvoc.bin Examples/RGB-D/TUM1.yaml /home/maxi/下载/rgbd_dataset_freiburg3_structure_notexture_near /home/maxi/下载/associations.txt BOOL_USE_VIEWER
```

![输入图片说明](https://foruda.gitee.com/images/1665143412144948675/ed25d88c_8668676.png "屏幕截图")

中途发生段错误退出
![输入图片说明](https://foruda.gitee.com/images/1665145290020533510/d7b55c26_8668676.png "屏幕截图")



又跑成一个数据集

先生成对应的associations的txt
```
python associate.py /home/maxi/下载/rgbd_dataset_freiburg1_xyz/rgb.txt /home/maxi/下载/rgbd_dataset_freiburg1_xyz/depth.txt > associations_rgbd_dataset_freiburg1_xyz.txt
```

```
./Examples/RGB-D/rgbd_tum Vocabulary/ORBvoc.bin Examples/RGB-D/TUM1.yaml /home/maxi/下载/rgbd_dataset_freiburg1_xyz /home/maxi/下载/associations_rgbd_dataset_freiburg1_xyz.txt BOOL_USE_VIEWER
```

![输入图片说明](https://foruda.gitee.com/images/1665146552841282287/cd9b8bdb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1665146579512348533/693b647c_8668676.png "屏幕截图")