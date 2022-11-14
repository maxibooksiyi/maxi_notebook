解决一下VPS小于3会挂掉的问题
![输入图片说明](https://foruda.gitee.com/images/1666026822110741323/5dcc217b_8668676.png "屏幕截图")
它这代码看着似乎有处理，所以有时候看到就是因为两个灭点坐标相同挂掉的？

像我录的D435i包跑line_feature挂掉的时候，遇到的情况就是VPS只检测到两个，但是还是打印出了三个，第三个和第二个一模一样。这种计算估计也算不下去，真正只检测到两个的时候应该采取另一种方法我觉得。比如第三个就沿用上一次的
![输入图片说明](https://foruda.gitee.com/images/1666028662204299930/c8741fc9_8668676.png "屏幕截图")


line_feature这里的processimage函数居然是返回一个VPS
![](https://foruda.gitee.com/images/1666029548360222423/0d1726d4_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1666029671048552621/1d6e1f78_8668676.png "屏幕截图")



VPS里面存的值似乎是这样的
![输入图片说明](https://foruda.gitee.com/images/1666030187225413387/d3b1dfc8_8668676.png "屏幕截图")

Mat类型赋值是可以这么赋值的
![输入图片说明](https://foruda.gitee.com/images/1666031014603798897/a8582a93_8668676.png "屏幕截图")



```

//判断提取出的消失点方向的夹角
{
     Eigen::Vector3d vp1, vp2, vp3;
     double angle_1, angle_2, angle_3;
     
     
     vp1 = Eigen::Vector3d(vps[0].at<float>(0,0), vps[0].at<float>(1,0), vps[0].at<float>(2,0));
     vp2 = Eigen::Vector3d(vps[1].at<float>(0,0), vps[1].at<float>(1,0), vps[1].at<float>(2,0));
     vp3 = Eigen::Vector3d(vps[2].at<float>(0,0), vps[2].at<float>(1,0), vps[2].at<float>(2,0));

      angle_1 = acos(abs(vp1.dot(vp2)/(vp1.norm()*vp2.norm())));
      angle_1 = (angle_1*180)/acos(-1.0);
      angle_2 = acos(abs(vp1.dot(vp3)/(vp1.norm()*vp3.norm())));
      angle_2 = (angle_2*180)/acos(-1.0);
      angle_3 = acos(abs(vp2.dot(vp3)/(vp2.norm()*vp3.norm())));
      angle_3 = (angle_3*180)/acos(-1.0);
      cout<<"angle between vps "<<angle_1<<" "<<angle_2<<" "<<angle_3<<endl;   
      
 if(!(angle_1>55 && angle_2>55 && angle_3>55))
  {
    cv::waitKey(1);
  }
  
}

      
	  for(auto &it_vp : vps)
	  {
	   cout<< "Final vanishing points is " << it_vp.at<float>(0,0)<<" "<<it_vp.at<float>(1,0)<<" "<<it_vp.at<float>(2,0)<<endl;
	  }
```


![输入图片说明](https://foruda.gitee.com/images/1666031387132071965/42f38746_8668676.png "屏幕截图")

这么改后再运行会有这个报错（在20221016_2包第一次出门的时候，之前这里没有挂掉的）
在20221016_2bag包第一次出门的时候，位姿突然飘了应该是也是因为那个时候结构线方向只有两个了，第一次出门那里也挂过一次，在我改了代码之后，我才知道那里出现过VPS的size为2的情况，在这之前位姿估计都是OK的,rviz的显示也都是OK的。
![](https://foruda.gitee.com/images/1666031835886545687/06f3193f_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1666031813330356212/4be84287_8668676.png "屏幕截图")
再改为这样再跑，前面那个报错么有了，说明作者还是对那些期刊做过一些处理，但是现在跑到之前挂的地方还是挂了，当然我赋值是生效了的。
![](https://foruda.gitee.com/images/1666032010778618216/2ff6273a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1666031992666532416/2e213d21_8668676.png "屏幕截图")

我把第三个的赋值改为1还是挂掉了
![输入图片说明](https://foruda.gitee.com/images/1666032245969036709/1b2f50f3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1666032229954937150/ea054732_8668676.png "屏幕截图")

我往前翻了下终端打印，发现我这个赋值还是混过了一阵子的，不是立马报错了的
![输入图片说明](https://foruda.gitee.com/images/1666032324251316895/8f4cd68a_8668676.png "屏幕截图")

改成这样的数字还是挂了
![输入图片说明](https://foruda.gitee.com/images/1666032596230925341/bf3549fb_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1666032609720227110/cf8e9a33_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1666032590854301166/94c007ad_8668676.png "屏幕截图")

改成这样，想让它不是个固定值，还是挂了
![输入图片说明](https://foruda.gitee.com/images/1666037170957699434/33d89f79_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1666037181011489934/681b78e1_8668676.png "屏幕截图")

但是前面有这种相同情况的就没有挂呀，到底是什么原因挂了呢，是不是时间太长了。
![输入图片说明](https://foruda.gitee.com/images/1666074559875295451/8addcf91_8668676.png "屏幕截图")


20221110
我用gdb的bt命令看了下
![输入图片说明](https://foruda.gitee.com/images/1668093502258282061/b5df011b_8668676.png "屏幕截图")
是在这个函数里面挂掉的应该。
![输入图片说明](https://foruda.gitee.com/images/1668093649889182149/eebd2ca1_8668676.png "屏幕截图")
是在这三句打印完后面挂掉的
![输入图片说明](https://foruda.gitee.com/images/1668093832120256212/7b982667_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1668094093241378792/de5b7287_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668094103153587725/9b4154f8_8668676.png "屏幕截图")

这回4没有打印出来，说明没有运行到这里
![输入图片说明](https://foruda.gitee.com/images/1668094316751359252/7edc4c30_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668094311933760381/2726b94c_8668676.png "屏幕截图")

现在可以确定，是在这个区间里挂的
![输入图片说明](https://foruda.gitee.com/images/1668094595316845055/42e35901_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1668095126467448581/ee00e90a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668095133785445142/64c73892_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1668095426488043864/700e8ad3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668095439747820000/8f3fc388_8668676.png "屏幕截图")


这么直接定位精确到是在哪句挂了
![输入图片说明](https://foruda.gitee.com/images/1668096177659922215/d93a1bc3_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668096198669909610/e64dd504_8668676.png "屏幕截图")

似乎就是这句
line_observe_check.erase(line_observe_check.begin() + ind_set[ind_set.size() - 1]);
![输入图片说明](https://foruda.gitee.com/images/1668096467580359672/6c517942_8668676.png "屏幕截图")

这三句的意思就是清除掉最后一个对吧
![输入图片说明](https://foruda.gitee.com/images/1668097731260768512/0bc6dce6_8668676.png "屏幕截图")

是不是没有探测到足够的结构线，就是三组，这里就会出问题。


20221111
这里多加个减1，完整跑完了！！！！！！！！！！！！！！！！！！！！！！！！！！没有挂掉了！！！！！！！！！！！！！！！！
20221017_1这个bag完整跑完了。
![](https://foruda.gitee.com/images/1668174229750136627/9b9571c4_8668676.png "屏幕截图")

20221016_2这个bag也能完整跑完了！！！！！！！！！！！！！！！！！
![](https://foruda.gitee.com/images/1668174687873989024/7151ff17_8668676.png "屏幕截图")

我原本还以为要大搞一番，很多函数变量弄清楚。

这可能也是乐趣所在吧。


此时对于灭点数小于3的处理还是用的作者原先的，似乎就复制之前的
![输入图片说明](https://foruda.gitee.com/images/1668175254385155094/9444b194_8668676.png "屏幕截图")


还有这样弄出的线特征去跑SLC-VIO的时候会不会中途飘了或者发散，这个也是需要验证一下的

这种通过终端打印一步步找到报错的位置，也是可取的。


rosbag record -O maxi_d435i_20221017_1_line_20221111.bag /linefeature_tracker/linefeature_1 /linefeature_tracker/linefeature_2 /linefeature_tracker/linefeature_3
录完整的线特征的包再去跑vins-fusion，完整跑完了，中途没有位姿发散，轨迹还不错，起点和终点对得上，但是感觉建图有些不对劲了，很多结构线似乎没有在rviz中显示，和之前相比。
![输入图片说明](https://foruda.gitee.com/images/1668182390943383465/2b0edb1a_8668676.png "屏幕截图")

![](https://foruda.gitee.com/images/1668182476477396064/7ff98497_8668676.png "屏幕截图")

感觉建的地图和之前比要结构线稀疏少了很多。
![输入图片说明](https://foruda.gitee.com/images/1668182547704047816/591ccdf5_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1668182630609722509/f4a76b3f_8668676.png "屏幕截图")


这是最后估计出的位姿，大概累计偏差三十厘米左右可以看出
![输入图片说明](https://foruda.gitee.com/images/1668182725622785183/78df3d89_8668676.png "屏幕截图")


还有感觉曼哈顿世界前后有点不重合，漂移了还是什么。有角度差了。


解决问题的长久之计还是把那些都弄懂。


ind_cs的意思是：ind是序号的意思
![输入图片说明](https://foruda.gitee.com/images/1668188406333374088/e7854afd_8668676.png "屏幕截图")
再看这就好理解一些了
![输入图片说明](https://foruda.gitee.com/images/1668188577390719435/fce98c7c_8668676.png "屏幕截图")

ind_cs.size()为3，更说明是存结构线的应该
![输入图片说明](https://foruda.gitee.com/images/1668247208367393481/a884a36a_8668676.png "屏幕截图")


删除一个不存在或者没有的东西就报错挂掉了嘛。
![输入图片说明](https://foruda.gitee.com/images/1668225311514503325/0e0580c7_8668676.png "屏幕截图")
应该就是这个erase函数造成的  free()  invalid pointer
![输入图片说明](https://foruda.gitee.com/images/1668226808390884511/321b69c3_8668676.png "屏幕截图")

https://www.lmlphp.com/user/151109/article/item/3808894/
![输入图片说明](https://foruda.gitee.com/images/1668226890627007179/007fb2bc_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1668226941730723379/bd313df0_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668226976737838984/9a0b57e9_8668676.png "屏幕截图")


https://zhuanlan.zhihu.com/p/419816011
![输入图片说明](https://foruda.gitee.com/images/1668227503699579556/e4f8e5cd_8668676.png "屏幕截图")
https://blog.csdn.net/qq_62677880/article/details/123520259
![输入图片说明](https://foruda.gitee.com/images/1668228530916873410/0d931f74_8668676.png "屏幕截图")


看了下C++ primer  ,erase确实是vector的一个基础函数。
https://blog.csdn.net/weixin_41969587/article/details/82587372
![输入图片说明](https://foruda.gitee.com/images/1668230669133548657/391652ea_8668676.png "屏幕截图")

vector的添加删除都是在末尾添加删除
![输入图片说明](https://foruda.gitee.com/images/1668233388083154058/5e2865cf_8668676.png "屏幕截图")

似乎vector删除元素只能这么一个个删掉？
https://blog.csdn.net/qq_37705385/article/details/123593950
![输入图片说明](https://foruda.gitee.com/images/1668233822743788465/97d18391_8668676.png "屏幕截图")
https://blog.csdn.net/Jason_Lee155/article/details/124968040
![输入图片说明](https://foruda.gitee.com/images/1668233897566521641/83bd9b8b_8668676.png "屏幕截图")


所以原作者那么写是有道理的


加上这句之后前进到maxitest 20221110_5_5了
![输入图片说明](https://foruda.gitee.com/images/1668236703561793259/443b57c4_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668236688849075153/324a8a24_8668676.png "屏幕截图")

这两个判断都加上，完整跑完了！！！！
![](https://foruda.gitee.com/images/1668236873807361501/07b311e6_8668676.png "屏幕截图")

这样再录线特征的包，跑SLC-VIO，效果比昨天晚上似乎好点但是感觉也没有好到哪去啊。
![输入图片说明](https://foruda.gitee.com/images/1668237856298922833/40018229_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668237924308446599/c39c59e9_8668676.png "屏幕截图")


不过我改为从第17秒处开始运行，效果还是和之前一样的，所以我感觉不是我改代码造成的，而很可能还是出门那一瞬间，可能曼哈顿世界不太对得上。导致留下的红色线或者检测到的和曼哈顿世界符合的结构线没有之前多
![输入图片说明](https://foruda.gitee.com/images/1668238124249610893/68ee3ddc_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1668238197675032158/374c039c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668238305730847766/0a019798_8668676.png "屏幕截图")

这就比较有意思了，我再跑跑其他数据集看看


另一个数据集很容易自己跑着跑着位姿数据突然冲了
![输入图片说明](https://foruda.gitee.com/images/1668239865327060798/d8e65f66_8668676.png "屏幕截图")

就算用我没改代码时录的线特征的bag跑也是到一些位置就突然冲了，所以应该不是我改代码的原因。
![输入图片说明](https://foruda.gitee.com/images/1668240052299829485/362d3e3e_8668676.png "屏幕截图")




line_fetaur跑MH_02的时候，开头20秒处挂掉的问题解决了，后面过来两三分钟出现这个原因挂掉的。
![](https://foruda.gitee.com/images/1668244693858793934/d09da144_8668676.png "屏幕截图")

注释掉assert(vps_.size() == 3);
再运行又有这个
![输入图片说明](https://foruda.gitee.com/images/1668247561804520510/751b5368_8668676.png "屏幕截图")

我之前只检测到两个灭点的时候,VP.size()还是可以为3的，看来我解决的是另一个挂掉的错误，还没有解决这个
![输入图片说明](https://foruda.gitee.com/images/1668248200186349534/e674e4c3_8668676.png "屏幕截图")

原作者是有在这里进行处理的，现在这代码我看明白了vps_.size()或者ind_cs.size()小于3就自己往里添一个。
![输入图片说明](https://foruda.gitee.com/images/1668248324521351893/26b949e4_8668676.png "屏幕截图")
下面这两句就是把末尾的复制出来，再加进去，值也是复制的
  cv::Mat a_vp = vps_.back().clone();
	  vps_.push_back(a_vp);


![输入图片说明](https://foruda.gitee.com/images/1668251031029129078/cd34d11b_8668676.png "屏幕截图")

在开着gdb的情况下我用line_feature把MH02完整跑完了，之前20秒会挂一次，2三分钟的时候会挂一次的
![](https://foruda.gitee.com/images/1668251415270897484/3f78de72_8668676.png "屏幕截图")
代码改动就是我加了这两处。讲道理之前没有开gdb的时候还是有挂掉的
![输入图片说明](https://foruda.gitee.com/images/1668251475323965892/9f86f63b_8668676.png "屏幕截图")

同样的代码，两次运行，一次完整运行完了，一次又出现了这个报错。
![输入图片说明](https://foruda.gitee.com/images/1668251795888525369/885b2472_8668676.png "屏幕截图")

我再重新运行一遍，MH_02又完整跑完了，是不是 assert(line_observe_check[order].size() == 4);  这块引起的报错我可以不管它。
![输入图片说明](https://foruda.gitee.com/images/1668253173389962012/e439d95d_8668676.png "屏幕截图")

刚刚又GDB模式下MH_02跑了四次，两次挂了，两次完整跑完了，挂了都是因为assert(line_observe_check[order].size() == 4);

都是在开头几十秒处挂的
![输入图片说明](https://foruda.gitee.com/images/1668259376834454095/8c6818a6_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1668259387695914546/bdb08c53_8668676.png "屏幕截图")



录了一个完整跑完line_feature的MH02的线特征的包，再去跑SLC-VIO，这回出现是因为SLC-VIO挂了，在开头不久处
因为 assert(max_z_col != max_y_col); 挂的，如果把这个注释掉运行，又会因为下面这个假设挂掉，这个假设不在SLC-VIO代码里面，因为是调用的什么库函数或者文件里面的代码。engin的
![输入图片说明](https://foruda.gitee.com/images/1668267184708724947/30c48cc0_8668676.png "屏幕截图")
我加了这段代码，再运行，还是有那样的   假设 ‘row >= 0 && row < rows() && col >= 0 && col < cols()’ 失败。   报错挂掉
![输入图片说明](https://foruda.gitee.com/images/1668266811759111964/ccb9a5c1_8668676.png "屏幕截图")

![](https://foruda.gitee.com/images/1668260900590490976/a0d54b02_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668266770227404250/38feba4d_8668676.png "屏幕截图")


先不急着改，先弄清楚这个代码的意思，似乎这块代码还挺重要的，是根据消失点探测曼哈顿世界方向
看了代码你会发现max_z_col 和 max_y_col 只会有0 1 2三种值。之前报错看就自己在对于两个相等的时候，让max_z_col=max_y_col+1，可能就会导致max_z_col变为4了，超出界限了
基于这个特点我把自己增加的代码改为这样了，然后再跑，可以把MH_02完整跑完了。
![ ](https://foruda.gitee.com/images/1668268548254149940/a96f77e2_8668676.png "屏幕截图")


这回真的是用SLC-VIO把MH_02完整跑完了！！！！
![输入图片说明](https://foruda.gitee.com/images/1668268502499100369/e377e0e0_8668676.png "屏幕截图")
最后的位置偏差
![](https://foruda.gitee.com/images/1668268694860317167/5d1c7b5f_8668676.png "屏幕截图")

感受一下完整跑完rviz所建的图，看这位姿轨迹，看来我那么强行赋值，没有造成位置漂移突变什么的啊。
![输入图片说明](https://foruda.gitee.com/images/1668268674470915084/67cd5f16_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668268754019575749/f95f9e70_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668268790438217763/85c611fd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668268826540936645/5703acfd_8668676.png "屏幕截图")

所以真的遇到错误的时候，不要盲目碰运气去调去改，可以先花点时间真正把这部分代码完全看懂啃透，甚至达到能跟别人讲的地步。

https://gitee.com/maxibooksiyi/slc-vio_ws/commit/0ad1d2d51c5c49a4eea57f24d1e78d6e844cfcf3
![输入图片说明](https://foruda.gitee.com/images/1668273728274800015/6e138de5_8668676.png "屏幕截图")


这是真正完整跑完的MH_02的SLC-VIO的RMSE，这样才能真正和vins形成对比
![输入图片说明](https://foruda.gitee.com/images/1668307443113109813/af6c6073_8668676.png "屏幕截图")

这个RMSE比vins-fusion还差了一点点....
![输入图片说明](https://foruda.gitee.com/images/1668307673173508413/308a8c1c_8668676.png "屏幕截图")


现在line_feature跑MH_04_difficult也跑完了，之前跑到一分多钟到外面那很黑的地方的时候会挂掉。
![输入图片说明](https://foruda.gitee.com/images/1668311698295609453/0d47df11_8668676.png "屏幕截图")

现在SLC-VIO跑MH_04_difficult也跑完了，在黑暗的地方位姿没有飘，还是依旧可以提取出结构特征的
![输入图片说明](https://foruda.gitee.com/images/1668312672741382599/0b5fcabc_8668676.png "屏幕截图")


MH_04跑完的RMSE感觉也就和vins-fusion持平，都是39厘米
![输入图片说明](https://foruda.gitee.com/images/1668313136220396505/dd8ea54d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668313183416966100/388bbaa9_8668676.png "屏幕截图")



line_feature跑MH_05_difficult全部跑完了，之前在1分20秒左右会挂。

SLC-VIO跑完MH_05
看着偏差有点大啊。
![输入图片说明](https://foruda.gitee.com/images/1668321203797666492/03347bc7_8668676.png "屏幕截图")
感觉可能是一开始就偏得较多导致的
![输入图片说明](https://foruda.gitee.com/images/1668321569832889531/66270e6e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1668321642295745525/f88970f8_8668676.png "屏幕截图")

之前只是跑了一小段，而且有难度的没跑，现在完整跑下来看到差距了！！！！！可能真的有可能改得还不如原先的vins


line_feature可以把MH_03跑完，之前是没有跑完的， line_feature是可以运行3分34秒，但没有跑完


MH_03应该是时间最长的，SLC-VIO也跑完了,这次的RMSE只有0.13，比双目IMU的0.23要高！！！！！

再跑MH_01，这回也完整跑完了，而且位姿没有发散，之前是二十秒会挂一次，后面可以跑完但是中途位姿在一个地方会飘很远。
![输入图片说明](https://foruda.gitee.com/images/1668336168067022012/3442d03b_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1668336257820615559/c66d5c85_8668676.png "屏幕截图")

evo评估了一下RMSE是25厘米。


V2_01 line_feature可以跑完，SLC-VIO也可以完整跑完，RMSE是10厘米，双目IMU 的vins-fusion在V2_01论文上是12厘米，看来这回赢一回，感觉是不是普遍在室内效果好一些。


SLC-VIO跑V1_02_medium也可以完整跑完，这个跑的我感觉曼哈顿世界的旋转不太对可能初始就没有估计好，但是跑完RMSE只有6厘米，比vins-fusion论文里面双目IMU的vins-fusion跑V1_02的RMSE10厘米要低。应该是最开始初始化的时候，视野内的那个垫子的曼哈顿和房间的曼哈顿不是平行的，而SLC-VIO估计的曼哈顿世界的旋转应该是以初始化时候看到的曼哈顿世界为准的，所以可能就导致了这样的情况，但是似乎对最后位姿估计的结果影响不大？看位姿精度依旧是有所提升的，但是曼哈顿世界的旋转估计这块是否可以逻辑上再优化一下。
![输入图片说明](https://foruda.gitee.com/images/1668393687066963124/d0ab8ee0_8668676.png "屏幕截图")


把V1_03_difficult这个包也跑完了，这个确实右端狂暴，各种转，跑的时候我心都是吊着的，最后RMSE是18厘米，同等情况下的vins-fusion是11厘米。

V2_02_medium跑完了，RMSE是9.5厘米，比同等vins下的10厘米要低（vins-fusion官方论文中双目IMU的vins-fusion在V2_02的RMSE），这回应该是最开始初始化的时候视野内参照物和房间基本平行，所以曼哈顿世界的旋转大体和房间对得上。

V2_03_difficult也跑完了，RMSE是24，比vinsfusion的27要小！！！！！！！！！！！！！！！看来现在确实可以说在室内场景里面，SLC-VIO的优化是起到效果了的！！！！！！效果更明显一些，这个bag包也是晃得很厉害的，

SLC-VIO完整跑完了
V2_03_difficult，RMSE是24，比vinsfusion的27要小！！！那目前为止，euroc的V系列的六个室内房间的包，五个SLC的RMSE都是比同条件下的vins-fusion低的，那差不多可以说明，在室内房间环境下，SLC-VIO确实结合结构化线特征是有效果的。在工厂的那个5个MH包里面，反而就没有那么明显，甚至还比vins-fusion略差一些，可能确实更适合在室内房间环境内跑跑？