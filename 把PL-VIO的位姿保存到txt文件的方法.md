把PL-VIO的位姿保存到txt文件的方法

我自己实现PLVIO输出位姿了，它的关键在于得自己先建好一个txt，并且yaml文件里的output_path里面路径也得带上文件名，因为也是看代码发现的，发现代码并没有对应文件名，再想到其他的yaml文件output_path里面路径最后是个txt，我也是在想要建什么类型的文件，看到其他的是建的txt，所以我也建个txt，再运行起来，这个txt里面有位姿数据了。因为也检查了，代码没有问题，有专门输出位姿到文件的代码，也被调用了的
![输入图片说明](https://foruda.gitee.com/images/1677675276060725197/d3b48b7c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1677675427246951712/55872fd3_8668676.png "屏幕截图")

位姿写到文件是在void pubOdometry(const Estimator &estimator, const std_msgs::Header &header, Eigen::Vector3d loop_correct_t,函数里面实现的，搜pubOdometry这个函数可以看到是被调用了的，所以剩下的就保证写的路径是OK的就可以了
![输入图片说明](https://foruda.gitee.com/images/1677675876825163126/93c4e181_8668676.png "屏幕截图")
路径的话我注释掉了这一句，让路径VINS_RESULT_PATH就是直接从yaml文件获得得到路径，而且带有txt文件的路径。
![输入图片说明](https://foruda.gitee.com/images/1677675924392323613/5bb760b6_8668676.png "屏幕截图")