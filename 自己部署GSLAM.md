![输入图片说明](https://foruda.gitee.com/images/1688389074307166849/6e54e159_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688389059814233441/a054a9ae_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688389043530135696/d6f81ac2_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1688389118372505891/daa38384_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1688391743908572753/04636397_8668676.png "屏幕截图")
https://github.com/zdzhaoyong/GSLAM
![输入图片说明](https://foruda.gitee.com/images/1688392165229879073/c02e85b9_8668676.png "屏幕截图")

这里确实没有单纯叫qrviz的
![输入图片说明](https://foruda.gitee.com/images/1688392693919338588/c407f8c0_8668676.png "屏幕截图")

cmake的时候就没有找到QT5！！！！
![输入图片说明](https://foruda.gitee.com/images/1688392764913882059/0f02c0e6_8668676.png "屏幕截图")

应该是这步我没有运行
![输入图片说明](https://foruda.gitee.com/images/1688392802201316551/fbabbf1e_8668676.png "屏幕截图")
运行了下确实没装
![输入图片说明](https://foruda.gitee.com/images/1688392917596459372/e05bab18_8668676.png "屏幕截图")

这回再cmake ..   QT是找到了的
![输入图片说明](https://foruda.gitee.com/images/1688392997798986224/054293ac_8668676.png "屏幕截图")
这回再sudo make install 是这样了
![输入图片说明](https://foruda.gitee.com/images/1688393491835445709/55772080_8668676.png "屏幕截图")

这回再运行```gslam qviz play -dataset /home/maxi/MH_01_easy/mav0/.euroc```弹出这样，但是似乎还是缺模块
![输入图片说明](https://foruda.gitee.com/images/1688393544936922635/1feeeae6_8668676.png "屏幕截图")
https://blog.csdn.net/footrip/article/details/103639958
![输入图片说明](https://foruda.gitee.com/images/1688393625890209398/1daac991_8668676.png "屏幕截图")
sudo apt-get install libcanberra-gtk-module
再运行```gslam qviz play -dataset /home/maxi/MH_01_easy/mav0/.euroc```就没有说缺那个包了
![输入图片说明](https://foruda.gitee.com/images/1688393747594457041/360ea22b_8668676.png "屏幕截图")

我这虽然跑起来了，但是没有显示轨迹

运行的时候你想查看ROS话题其实是没有的
![输入图片说明](https://foruda.gitee.com/images/1688393886071255557/a86923d8_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1688394177762845466/df362af0_8668676.png "屏幕截图")

而且我感觉这有个可以一帧一帧点着前进运行的很实用，真正调试SLAM确实应该这样调试。
![输入图片说明](https://foruda.gitee.com/images/1688394345475098649/fb81b997_8668676.png "屏幕截图")