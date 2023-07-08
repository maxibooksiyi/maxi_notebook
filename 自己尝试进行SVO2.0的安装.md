自己尝试进行SVO2.0的安装

我首先参考这个教程
https://blog.csdn.net/qq_39441268/article/details/120674076?spm=1001.2101.3001.6650.17&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-17-120674076-blog-121655393.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-17-120674076-blog-121655393.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=19


```
sudo apt-get install python-catkin-tools python-vcstool
sudo apt-get install libglew-dev libopencv-dev libyaml-cpp-dev 
sudo apt-get install libblas-dev liblapack-dev libsuitesparse-dev
```


![输入图片说明](https://foruda.gitee.com/images/1688735645621308033/8aa512f6_8668676.png "屏幕截图")

我发现这就是SVO2.0官方给的部署步骤
![输入图片说明](https://foruda.gitee.com/images/1688787837465502625/fe2438cd_8668676.png "屏幕截图")

https://www.yii666.com/blog/501731.html?action=onAll
![输入图片说明](https://foruda.gitee.com/images/1688794879743341653/6be5fa3c_8668676.png "屏幕截图")

他们说的其实就是指这个文件，现在知道他们所说的改是改什么了
![输入图片说明](https://foruda.gitee.com/images/1688794910976971879/06ba54a3_8668676.png "屏幕截图")

注意这些依赖库和SVO是平级关系，都放在src文件夹下
https://blog.csdn.net/iwanderu/article/details/126557733
![输入图片说明](https://foruda.gitee.com/images/1688795168355146079/f333477c_8668676.png "屏幕截图")

https://blog.csdn.net/qq_43111963/article/details/119786538?spm=1001.2101.3001.6650.7&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromBaidu%7ERate-7-119786538-blog-126557733.235%5Ev38%5Epc_relevant_sort_base1&utm_relevant_index=8
![输入图片说明](https://foruda.gitee.com/images/1688795264160337320/3d339509_8668676.png "屏幕截图")

看yaml文件里面第一个要下载的
还真有个catkin/catkin_simple的仓库
https://github.com/catkin/catkin_simple
![输入图片说明](https://foruda.gitee.com/images/1688830659755834465/5a0a5639_8668676.png "屏幕截图")

用xiyou把ubuntu端的V 配好，现在git clone OK了
![输入图片说明](https://foruda.gitee.com/images/1688833270875563534/0a25e81b_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1688833307102711696/1c3aa14a_8668676.png "屏幕截图")