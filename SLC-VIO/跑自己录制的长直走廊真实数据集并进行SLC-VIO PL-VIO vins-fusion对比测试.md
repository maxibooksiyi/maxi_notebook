跑自己录制的长直走廊真实数据集
![输入图片说明](https://foruda.gitee.com/images/1677646019926426430/1eedd947_8668676.png "屏幕截图")

其实x轴还是挺准的，横向偏移较大，这个轨迹大概有110米长了
![输入图片说明](https://foruda.gitee.com/images/1677646008440561311/434d7c1f_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1677646091307235012/6b9083b0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677646141684504719/aad21532_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677646167722493659/2a5b57d8_8668676.png "屏幕截图")


我又录了第二个bag包D435i_stereo_imu_20230301_2.bag，这回起点和终点是完全吻合的跑SLC-VIO，可以看出，就横向漂移大写，其他的都很小。
![](https://foruda.gitee.com/images/1677648887331762208/186a5628_8668676.png "屏幕截图")
2.3618 0.0713 0.0147     5.5781 0.0051  0.0002 =5.5834   2.3629

你看两个bag包跑下来，SLC-VIO横向偏移都差不多在2.2米左右。
偏差百分之二

我拿原始的vins-fusion跑完了，偏了这么多。
![输入图片说明](https://foruda.gitee.com/images/1677653411605088955/070fe2ab_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677653505296489181/0db82e24_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677656130319354594/ff323a7c_8668676.png "屏幕截图")
4.2521 1.5118 0.0610     18.0804  2.2855  0.0037 =20.3696   取根号 4.5133


PL-VIO跑了下，可能没有专门初始化，有点小影响。
![输入图片说明](https://foruda.gitee.com/images/1677656756735029027/9b0aea0c_8668676.png "屏幕截图")
我改为从第几秒处开始运行PL-VIO， 相对好了点，还是整体不太行。
![](https://foruda.gitee.com/images/1677657086966942602/7cd462c5_8668676.png "屏幕截图")
改为从bag包第五秒开始运行，相对好了点，但是整体还是不太行的。
![输入图片说明](https://foruda.gitee.com/images/1677658236295749673/30cbd453_8668676.png "屏幕截图")

我重新专门为PL-VIO录了个包，加入最开始初始化的过程，没想到它直接初始化就飘了，没有意思，那就实际是什么样就怎么写吧。
![输入图片说明](https://foruda.gitee.com/images/1677659755863132474/091977a8_8668676.png "屏幕截图")


输出路径写在yaml文件里面的
![输入图片说明](https://foruda.gitee.com/images/1677660923105380096/d356c2b6_8668676.png "屏幕截图")


我绘制出了SLC-VIO和原始vins的轨迹对比图，基于D435i_stereo_imu_20230301_2.bag的
![输入图片说明](https://foruda.gitee.com/images/1677661187606015553/30a0449f_8668676.png "屏幕截图")

改成这样的命令就可以只显示xy了。`evo_ape tum vio.tum result.csv -va --plot --plot_mode xy`
![输入图片说明](https://foruda.gitee.com/images/1677661439014293419/ece82f37_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677662198329862785/d91b5d7e_8668676.png "屏幕截图")

命令里面去掉--va   可以变为从起点对齐，这个效果更为明显一点。
![输入图片说明](https://foruda.gitee.com/images/1677669861721898014/2fce1e20_8668676.png "屏幕截图")

PL-VIO的输出结果似乎是放在这里了
![输入图片说明](https://foruda.gitee.com/images/1677671886975560830/65abdc9b_8668676.png "屏幕截图")

找到也是受这里的启发
![输入图片说明](https://foruda.gitee.com/images/1677671922632977207/fad9d341_8668676.png "屏幕截图")

这回也是从第4.几秒开始跑PL-VIO，基于D435i_stereo_imu_20230301_2.bag的
![输入图片说明](https://foruda.gitee.com/images/1677672214648831779/cce61c7b_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677672260986059998/84a923e4_8668676.png "屏幕截图")

或者自己改改，它这有保存位姿的代码，它保存过的
![输入图片说明](https://foruda.gitee.com/images/1677672381759019397/a5917d05_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677673019728255301/31d414e7_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677673048605135466/90b798a5_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677674521172518404/8e17df0d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677674609387130251/48725775_8668676.png "屏幕截图")
我自己实现PLVIO输出位姿了，它的关键在于得自己先建好一个txt，并且yaml文件里的output_path里面路径也得带上文件名，因为也是看代码发现的，发现代码并没有对应文件名，再想到其他的yaml文件output_path里面路径最后是个txt，我也是在想要建什么类型的文件，看到其他的是建的txt，所以我也建个txt，再运行起来，这个txt里面有位姿数据了。因为也检查了，代码没有问题，有专门输出位姿到文件的代码，也被调用了的
![输入图片说明](https://foruda.gitee.com/images/1677675276060725197/d3b48b7c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677675427246951712/55872fd3_8668676.png "屏幕截图")

位姿写到文件是在void pubOdometry(const Estimator &estimator, const std_msgs::Header &header, Eigen::Vector3d loop_correct_t,函数里面实现的，搜pubOdometry这个函数可以看到是被调用了的，所以剩下的就保证写的路径是OK的就可以了
![输入图片说明](https://foruda.gitee.com/images/1677675876825163126/93c4e181_8668676.png "屏幕截图")
路径的话我注释掉了这一句，让路径VINS_RESULT_PATH就是直接从yaml文件获得得到路径，而且带有txt文件的路径。
![输入图片说明](https://foruda.gitee.com/images/1677675924392323613/5bb760b6_8668676.png "屏幕截图")

再跑了下...
![输入图片说明](https://foruda.gitee.com/images/1677676644783536144/d28e37c4_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1677676723416782084/2e1ab1a7_8668676.png "屏幕截图")

然后终于画出这个图了！！！！，看来三种文件格式不同也是可以的。`evo_traj tum vio.
tum plvio_result.txt --ref=result.csv -p --plot_mode=xy`
![输入图片说明](https://foruda.gitee.com/images/1677676939952190827/7ed6583e_8668676.png "屏幕截图")

这些图也是有的
![输入图片说明](https://foruda.gitee.com/images/1677677103984810734/4c6806a8_8668676.png "屏幕截图")

我怀疑是不是PL-VIO 相机IMU外参不太对啊？

我看了下外参没什么问题，相机内参差的有点大改过来再跑立马效果不一样了！！！！初始化也没有那么容易飘了，而且高度也稳定了
![输入图片说明](https://foruda.gitee.com/images/1677679714959050913/57b5b445_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1677681313400757010/d4495ce1_8668676.png "屏幕截图")

这个结果就有说服力很多了！！！！
![输入图片说明](https://foruda.gitee.com/images/1677679921089975812/2cd862df_8668676.png "屏幕截图")
还是这个图最明显
![输入图片说明](https://foruda.gitee.com/images/1677680319379541119/09531e01_8668676.png "屏幕截图")

我再把PL-VIO真正从bag包的0开始跑，上次开始开始几秒后开始跑的，这回rviz里地图的线特征多多了
![输入图片说明](https://foruda.gitee.com/images/1677681629266965458/ef5ac1cf_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677681686072275580/420de624_8668676.png "屏幕截图")

那么再这回的结果看，PL-VIO和vins-fusion的结果差不多，稍微好一点，那这更能说明加入结构化线特征才有更为明显的效果啊
4.0816 1.4754 0.4899  16.6595 2.1768  0.2400 =19.0763 取根号 4.3676
![输入图片说明](https://foruda.gitee.com/images/1677681833797465133/b422b3e6_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677681867619255732/51863b13_8668676.png "屏幕截图")

这是SLC-VIO不加共面线残差跑完D435i_stereo_imu_20230301_2.bag的结果
![输入图片说明](https://foruda.gitee.com/images/1677690087535467922/aa3caa52_8668676.png "屏幕截图")
2.2928  0.2418  0.0826

5.2569 0.0585 0.0068 =5.3222 再取根号 2.3070  居然比我加上共面线还好了几厘米，惭愧惭愧。



20230509
用这个命令可以让轨迹这么对齐
就是多加个-va
```
evo_traj tum vins-fusion.csv PL-VIO.txt --ref=ours.tum -va -p --plot_mode=xy
```

![输入图片说明](https://foruda.gitee.com/images/1683624214343304583/753fba08_8668676.png "屏幕截图")