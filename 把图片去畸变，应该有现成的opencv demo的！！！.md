把图片去畸变，应该有现成的opencv demo的！！！

https://github.com/ZhangAoCanada/Camera-Undistortion
![输入图片说明](https://foruda.gitee.com/images/1683367981829675532/58a695a2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1683367989917065631/9dbb577c_8668676.png "屏幕截图")
https://github.com/ZhangAoCanada/Camera-Undistortion/blob/master/calibration_para_saved/libration_para.yml
![输入图片说明](https://foruda.gitee.com/images/1683368176987410160/f178c080_8668676.png "屏幕截图")

视觉SLAM十四讲里面有图像去畸变的代码
https://blog.csdn.net/qq_33898609/article/details/107591302?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_baidulandingword~default-1-107591302-blog-106089841.235^v32^pc_relevant_default_base3&spm=1001.2101.3001.4242.2&utm_relevant_index=4
![输入图片说明](https://foruda.gitee.com/images/1683374830576550433/3820d47c_8668676.png "屏幕截图")

用高翔的代码实现了去畸变，而且它给的例子正好是euroc数据集的例子！！！！
![输入图片说明](https://foruda.gitee.com/images/1683378780560676381/7196839a_8668676.png "屏幕截图")
编译是在每章的文件夹里面新建一个build文件夹，按照普通C++工程编译
![输入图片说明](https://foruda.gitee.com/images/1683379413553248457/163a0fa9_8668676.png "屏幕截图")

编译完成后把可执行文件拷贝到这个文件夹下，运行即可，之所以是这个文件夹下是因为代码里写的图片的相对路径决定的。
![输入图片说明](https://foruda.gitee.com/images/1683379504158233946/223448e1_8668676.png "屏幕截图")