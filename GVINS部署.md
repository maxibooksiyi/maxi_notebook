我在之前部署了vins-fusion的ubuntu上（也就意味着有Eigen ceres opencv）部署下GVINS

git clone到工作空间然后catkin_make

![输入图片说明](https://images.gitee.com/uploads/images/2022/0307/215631_3fd391da_8668676.png "屏幕截图.png")

想二进制安装发现tab不出来，然后看GVINS readme告诉要看这里装gnss，发现也是港科大提供的一个包。
![输入图片说明](https://images.gitee.com/uploads/images/2022/0307/215852_0b772dc5_8668676.png "屏幕截图.png")

参照 https://github.com/HKUST-Aerial-Robotics/gnss_comm#2-build-gnss_comm-library  装了下这个发现已经装了
sudo apt-get install libgoogle-glog-dev
![输入图片说明](https://images.gitee.com/uploads/images/2022/0307/220032_81e04a76_8668676.png "屏幕截图.png")

我把gnss_comm功能包和GVINS功能包放在同一个工作空间下编译，于是就百分之百编译完了，不用先编译gnss_comm再编译GVINS
![输入图片说明](https://images.gitee.com/uploads/images/2022/0307/220617_d70a95bc_8668676.png "屏幕截图.png")
![输入图片说明](https://images.gitee.com/uploads/images/2022/0307/220317_bf76a277_8668676.png "屏幕截图.png")