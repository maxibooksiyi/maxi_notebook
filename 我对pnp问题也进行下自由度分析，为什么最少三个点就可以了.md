清楚了对极几何约束求本质矩阵之后


我对pnp问题也进行下自由度分析，为什么最少三个点就可以了
![输入图片说明](https://foruda.gitee.com/images/1690019117417304395/8734bd82_8668676.png "屏幕截图")

pnp按理是6个自由度

或者三个点的xyz都算上是9个变量？正好求一个矩阵？

这个直接构建一个变换阵，12个未知数，这个好理解啊！！！！！
https://it.cha138.com/php/show-32734.html
![输入图片说明](https://foruda.gitee.com/images/1690019290122624105/b4e3fa40_8668676.png "屏幕截图")
拍自《视觉SLAM十四讲》P182
![输入图片说明](https://foruda.gitee.com/images/1690019594983343168/6ce275be_8668676.png "屏幕截图")