我应该需要在feature manager里面加个 数据结构存储筛选出来的共面的结构线，同时加个函数，就是选择共面的结构线。然后在主函数里面一次循环执行一次。


![输入图片说明](https://foruda.gitee.com/images/1670060061433363396/0db05445_8668676.png "屏幕截图")

或者再 每次更新结构线的时候，我们就更新一次共面线呗，在更新结构线的函数位置运行我们的那个函数，那就做到同步更新了。



只需要在每次执行ceres优化之前运行一次就可以了。
![输入图片说明](https://foruda.gitee.com/images/1670064547694306084/c154b527_8668676.png "屏幕截图")


这里可以得到所有的线特征。
![](https://foruda.gitee.com/images/1670076373193787470/e268f99d_8668676.png "屏幕截图")
似乎输出所有的线特征都是这么弄的
![输入图片说明](https://foruda.gitee.com/images/1670077136426068021/a3f4c109_8668676.png "屏幕截图")


有必要把feature_manager啃透，这样才能比较好地去改。

线特征是存在这里，这是所有的线特征
![输入图片说明](https://foruda.gitee.com/images/1670079401519028802/6df3075d_8668676.png "屏幕截图")
单个的线特征的类的定义在这里
![输入图片说明](https://foruda.gitee.com/images/1670079426607131042/d76920ec_8668676.png "屏幕截图")

对于原始vins也是这么弄的，单一的特征点有一个类，然后FeatureManager里面管理滑窗内所有特征点。
![输入图片说明](https://foruda.gitee.com/images/1670080512134720964/4954e8dc_8668676.png "屏幕截图")、


现在应该知道有方法可以拿到滑窗内所有结构线的端点坐标了对吧。


featuremanager里面曼哈顿世界系的端点坐标是这么得到的，这个应该是还没有用逆深度表示的时候的参数吧？可以打印出来看看。
![输入图片说明](https://foruda.gitee.com/images/1670088809029171161/3fcd12df_8668676.png "屏幕截图")

应该有专门存储逆深度表示法的变量表示吧，

![输入图片说明](https://foruda.gitee.com/images/1670091914966918104/8c8d7ea0_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1670089244061340407/820e666a_8668676.png "屏幕截图")


我现在发现获取滑窗内某个参数的所有的值的写法都是一样的
![输入图片说明](https://foruda.gitee.com/images/1670091812028471884/73cae48a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670091844536091057/d976c734_8668676.png "屏幕截图")


ptl_1就由那交点坐标组成!!!!!，现在知道L系下什么意思了
![输入图片说明](https://foruda.gitee.com/images/1670092182866346482/1c4bb4ce_8668676.png "屏幕截图")

按理结构线的交点坐标是有这三种写法的，它的L系就是先统一成一种写法，就是非零值都写在前两位，然后再转为曼哈顿世界系下的交点坐标。
![输入图片说明](https://foruda.gitee.com/images/1670092676753246414/cbd7d8d7_8668676.png "屏幕截图")

这么来看feature_manager里面的参数还挺全面的，更准确地说是lineFeaturePerId类，有线段在各个坐标系下的端点坐标，有结构线在曼哈顿世界系下的交点坐标以及逆深度表示法的两个参数的值，都有了。

从这可以看出，我的残差计算函数需要写在符合ceres的格式里面，和雅可比的计算一起写了，仿照他们这种格式写。当然我们先写个小函数，先把单纯计算残差的程序写好先。
https://gitee.com/maxibooksiyi/slc-vio_ws/blob/master/VINS-Fusion/structural_vio/src/factor/line_projection_factor.cpp

那我们就可以模仿他们这计算残差的函数里面是如何获取到滑窗里所有变量的值的对吧，就可以先模仿这个函数来写嘛！！！！！
![输入图片说明](https://foruda.gitee.com/images/1670096423134277958/7c1fff4b_8668676.png "屏幕截图")


会发现这里的代码和论文里的重投影误差公式对应
![输入图片说明](https://foruda.gitee.com/images/1670098070413904082/6b9af90d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670098087786926326/ef15c175_8668676.png "屏幕截图")

正好这两处代码就对应这两处公式
![输入图片说明](https://foruda.gitee.com/images/1670098175274863981/7aa3780e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670098203110064550/b533f7c6_8668676.png "屏幕截图")

那后面接着雅可比计算的公式也找到了，你会发现，论文里的4.4.2节就对应着bool ProjectionStructuralLine_Oneframe::Evaluate(const double*const* parameters, double* residuals, double** jacobians) const  这个函数里的代码！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！
![输入图片说明](https://foruda.gitee.com/images/1670098239490859449/819750be_8668676.png "屏幕截图")

这种论文公式和代码都能对得起来的感觉就很爽啊。


现在再看vins-mono这里的代码是不是就有感觉了！！！！！！！这里就是计算重投影误差的，之前听课也理解了重投影误差的过程。
![输入图片说明](https://foruda.gitee.com/images/1670130976386485566/0e5b935d_8668676.png "屏幕截图")

再来看崔华坤的PPT也是很有感觉了！！！！所以真正自己动手去改比单纯在那看课程要好些，要理解得深一些。
![输入图片说明](https://foruda.gitee.com/images/1670132869175009074/954e8c52_8668676.png "屏幕截图")


evaluate函数是用ceres的固定的写法，应该是的
https://blog.csdn.net/weixin_38216573/article/details/121816838
![输入图片说明](https://foruda.gitee.com/images/1670133709679375704/3f577cb4_8668676.png "屏幕截图")
evaluate函数最后是放在这个ceres的类里了嘛
![输入图片说明](https://foruda.gitee.com/images/1670137768880219527/48dbd38d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670137806013340478/d090e20e_8668676.png "屏幕截图")

这里很好总结了这三者的关系，也是我想说的
![输入图片说明](https://foruda.gitee.com/images/1670135297884420063/e9c97601_8668676.png "屏幕截图")

https://www.zybuluo.com/Xiaobuyi/note/890320
![输入图片说明](https://foruda.gitee.com/images/1670149930589227254/9c3e4c86_8668676.png "屏幕截图")

http://www.ceres-solver.org/nnls_modeling.html



通过RANSAC选取共面的结构线，我觉得可以这么做,确实真正叫你自己写个提取算法，也不知道怎么弄才好，不如RANSAC了。

就是拿到所有结构线的曼哈顿世界系下的交点坐标之后，可以通过RANSACA选出那些是平行的，就像他们当初选出哪些是共灭点的平行线一样。   到时候选一组四边形的也可以这么弄，但凡这种带有微小误差的选取似乎都可以这么弄。
真正自己写后就会发现，确实就得用RANSAC，如果没有RANSAC你自己也应该会写一个这样的类似的出来。


可以暂时不定一个大的目标，比如明天一天就把RANSAC写出来，其他的都不弄，基本RANSAC选出共面线，残差什么的自然就有了对吧。所以这个RANSAC是一个核心。


估计还是得老方法，那就是先把原本RANSAC的代码啃透，才可能自己去写。


 14:20:21
其实感觉可以不用ransac，就每个点跟他相近高度的点的数量都存下来，取出最多的那个作为面就好了我觉得。

 14:20:34
不用ransac也可以的，本身就那些线嘛

 14:20:47
不用随机抽取对吧

 14:21:24
而且我们是拿那些已经就是观察次数超过8次的线才拿出来做共面的约束


可以用pair数据类型或者map数据类型。
![输入图片说明](https://foruda.gitee.com/images/1670331074056206712/c3b0369e_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670331092927453423/d3222bd7_8668676.png "屏幕截图")
https://blog.csdn.net/mlm5678/article/details/82721331
![输入图片说明](https://foruda.gitee.com/images/1670333162227754154/3cd66a60_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670333261384315488/02aaef47_8668676.png "屏幕截图")

我这么写编译没有问题。
![输入图片说明](https://foruda.gitee.com/images/1670333846431024194/4ad9212b_8668676.png "屏幕截图")

要想把终端刷屏打印去了，就可以把这些cout注释掉，或者自己想终端打印，就写cout
![输入图片说明](https://foruda.gitee.com/images/1670340570652160565/1bb34b10_8668676.png "屏幕截图")

打印输出可以模仿这里的写法
![输入图片说明](https://foruda.gitee.com/images/1670340654800875252/d236caf6_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1670341856300977082/59733f50_8668676.png "屏幕截图")


我决定在这里加上我的函数试试
![输入图片说明](https://foruda.gitee.com/images/1670344848887205084/2fccaa56_8668676.png "屏幕截图")
也就是放在三角化之后和优化之前的位置
![输入图片说明](https://foruda.gitee.com/images/1670345126090122987/613004c8_8668676.png "屏幕截图")

我的打印有效果了，可以看到具体的值了，从这看感觉单位可能是米。
![输入图片说明](https://foruda.gitee.com/images/1670345117457015009/cfa5144a_8668676.png "屏幕截图")

基本可以确认，单位应该就是米
![输入图片说明](https://foruda.gitee.com/images/1670345666289274902/ce422f75_8668676.png "屏幕截图")

也确实是三角化后才能得到线的端点在世界系下的坐标。线的三角化可以是依靠点的三角化来的。所以我的函数放在三角化之后和优化之前是合适的。
![输入图片说明](https://foruda.gitee.com/images/1670349846930738904/65cde28a_8668676.png "屏幕截图")

实际也确实是这样，初始位姿估计完了之后就开始滑窗优化。
![](https://foruda.gitee.com/images/1670350173475116018/af9d1aeb_8668676.png "屏幕截图")

注意一点，ptl1和ptl_1是不同的，特征管理器里面放的ptl1
![输入图片说明](https://foruda.gitee.com/images/1670350867049279425/1bc4a580_8668676.png "屏幕截图")


可以看到原本的代码里面pair的这种用法也不少。
![输入图片说明](https://foruda.gitee.com/images/1670407932337143776/437ddc83_8668676.png "屏幕截图")


https://blog.csdn.net/change_any_time/article/details/125453719
![输入图片说明](https://foruda.gitee.com/images/1670423530059030990/7e3e359e_8668676.png "屏幕截图")

https://blog.csdn.net/subfate/article/details/111801015
![输入图片说明](https://foruda.gitee.com/images/1670474339882876863/ada30264_8668676.png "屏幕截图")

https://www.cnblogs.com/mlLrq/p/16199995.html
![输入图片说明](https://foruda.gitee.com/images/1670474830844661048/f51a512e_8668676.png "屏幕截图")


https://blog.csdn.net/liu_yuan_kai/article/details/86243321
![输入图片说明](https://foruda.gitee.com/images/1670475313823253697/92fa6467_8668676.png "屏幕截图")
https://blog.csdn.net/yu12345678900/article/details/45841547?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_baidulandingword~default-5-45841547-blog-86243321.pc_relevant_recovery_v2&spm=1001.2101.3001.4242.4&utm_relevant_index=8
![输入图片说明](https://foruda.gitee.com/images/1670475290758226229/d20f59e0_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1670487741989872377/01cf33db_8668676.png "屏幕截图")



刚刚发现，这两个的函数是一起执行的，莫非还可以叠加着进行多次ceres优化？这个操作就有点迷了。
它似乎是先单独优化结构线参数，再把结构线和其他参数联合优化，这么两步来走的。这操作有点意思啊。我之前跑的时候都是这么跑的。
![输入图片说明](https://foruda.gitee.com/images/1670559563766137217/12d7b75b_8668676.png "屏幕截图")


这个函数就是一个标准的完整的优化函数了。
```
void Estimator::onlyStructuralLineOpt()
{
 //固定pose， 只优化line的参数，用来调试line的一些参数，看ba优化出来的最好line地图是啥样
    ceres::Problem problem;
    ceres::LossFunction *loss_function;
    loss_function = new ceres::CauchyLoss(1.0);
    for (int i = 0; i < WINDOW_SIZE + 1; i++)    // 将窗口内的 p,q 加入优化变量
    {
        ceres::LocalParameterization *local_parameterization = new PoseLocalParameterization();
        problem.AddParameterBlock(para_Pose[i], SIZE_POSE, local_parameterization);  // p,q
	
	// 固定 pose
         problem.SetParameterBlockConstant(para_Pose[i]);
   }

 
 //添加世界系下的Rws
   ceres::LocalParameterization *local_parameterization = new PoseLocalParameterization();
    problem.AddParameterBlock(para_Rws[0], SIZE_POSE, local_parameterization);  

//         if(solver_flag  != INITIAL && If_Rws_constant)
       problem.SetParameterBlockConstant(para_Rws[0]);
  
    vector2double();
    // 将那些保存在 vector向量里的参数 移到 double指针数组里去

    // 所有特征
    int f_m_cnt = 0;
    int feature_index = -1;
    for (auto &it_per_id : f_manager.linefeature)
    {
        it_per_id.used_num = it_per_id.linefeature_per_frame.size();                // 已经被多少帧观测到， 这个已经在三角化那个函数里说了
        if (!(it_per_id.used_num >= LINE_MIN_OBS && it_per_id.is_triangulation /*&& it_per_id.triangulate_frame_count < WINDOW_SIZE-1*/))  // 如果这个特征才被观测到，那就跳过。实际上这里为啥不直接用如果特征没有三角化这个条件。
            continue;

        ++feature_index;            // 这个变量会记录feature在 para_Feature 里的位置， 将深度存入para_Feature时索引的记录也是用的这种方式
        /*
        std::cout << para_LineFeature[feature_index][0] <<" "
                << para_LineFeature[feature_index][1] <<" "
                << para_LineFeature[feature_index][2] <<" "
                << para_LineFeature[feature_index][3] <<"\n";
        */
   
	
	it_per_id.solve_flag = 1;
        int imu_i = it_per_id.triangulate_frame_count;
	int imu_j;
        for (auto &it_per_frame : it_per_id.linefeature_per_frame)
        {
            imu_j = it_per_frame.In_frame_count;
	     Vector4d obs = it_per_frame.lineobs;    
           
           
	    // 在第j帧图像上的观测
            ProjectionStructuralLine *f = new ProjectionStructuralLine(obs, it_per_id.Rsl, ric[0], tic[0]); 
	   //重投影参差的构造函数，给一些固定的参数赋值
            problem.AddResidualBlock(f, loss_function,
                                     para_Pose[imu_j],
                                     para_Rws[0],
				     para_structural_line[feature_index]);
	 
            f_m_cnt++;
        }
    }

    if(feature_index < 3)
    {
        return;
    }
    
//     cout<<"before optimization Rcs "<<endl;
//     for(int i=0; i<=WINDOW_SIZE; i++)
//     {
//       for(int j=0; j<7;j++)
//       {
// 	cout<<" "<<para_Rcs[i][j];
//       }
// 	cout<<endl;
//     }
    
    ceres::Solver::Options options;
    options.linear_solver_type = ceres::DENSE_SCHUR;
    //options.trust_region_strategy_type = ceres::DOGLEG;
    options.max_num_iterations = NUM_ITERATIONS;
    ceres::Solver::Summary summary;
    ceres::Solve (options, &problem, & summary);
    
    double2vector();
//     std::cout << summary.FullReport()<<std::endl;

    f_manager.removeLineOutlier(Ps,tic,ric,Rws);
}
```


话说我残差项的协方差没有加啊，那个占比！！！！！！！！！！！！！！

https://blog.csdn.net/qq_38663663/article/details/98882223
![输入图片说明](https://foruda.gitee.com/images/1670568614572907481/15fe4d04_8668676.png "屏幕截图")

return是不能返回两个的，现在明白为什么很多返回值是写在函数传入参数里面了吧。
![输入图片说明](https://foruda.gitee.com/images/1670568638299973893/52aa715d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670568760199980062/790e1352_8668676.png "屏幕截图")

vector做函数参数传地址的时候可以这么写。
![输入图片说明](https://foruda.gitee.com/images/1670570444135371285/fe9f0fd7_8668676.png "屏幕截图")



20221209

然后我运行了下，很快挂掉了。是不是我的协方差还没有加，加上协方差之后也还是很快挂掉了
![输入图片说明](https://foruda.gitee.com/images/1670599515650070419/2c922423_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1670600123328772291/c17df40b_8668676.png "屏幕截图")



用gdb调试跑了下
![输入图片说明](https://foruda.gitee.com/images/1670637344980893536/5fe19803_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1670637526108309444/ad5199fd_8668676.png "屏幕截图")


w问题好像出在这个输入变量coplaneLine_pos

应该还没有运行到这句，因为终端还没有打印。
![输入图片说明](https://foruda.gitee.com/images/1670638051725358874/d213894d_8668676.png "屏幕截图")

从终端打印可以看出是这个区间的出了问题。
![输入图片说明](https://foruda.gitee.com/images/1670643974507876878/b70eb460_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670644200546314589/3f97502d_8668676.png "屏幕截图")

这回确定问题出在哪句了，确实是这句。
![](https://foruda.gitee.com/images/1670644372613294397/d275e1d4_8668676.png "屏幕截图")
应该得这么push_back才行
![输入图片说明](https://foruda.gitee.com/images/1670644986698351223/a193b549_8668676.png "屏幕截图")


https://blog.csdn.net/Jason_Lee155/article/details/124968040
![输入图片说明](https://foruda.gitee.com/images/1670645432697797800/f22082c8_8668676.png "屏幕截图")


注释掉这句之后能跑一段时间了，然后挂掉，注释掉哪句是因为后来发现那句根本不应该写在那。是一句没用的，CoplaneLine_stage应该是在下一个循环去用。
![](https://foruda.gitee.com/images/1670648288925275687/86cedc8d_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670648251269845860/69655e2c_8668676.png "屏幕截图")
我猜应该是这句这种写法的问题
![](https://foruda.gitee.com/images/1670648324747566300/6dd1df7f_8668676.png "屏幕截图")

https://www.pudn.com/news/6228dc0f9ddf223e1ad281cc.html
![输入图片说明](https://foruda.gitee.com/images/1670655054099323626/85dfafc1_8668676.png "屏幕截图")

https://blog.csdn.net/VariatioZbw/article/details/116485536
![输入图片说明](https://foruda.gitee.com/images/1670660443176013510/e5984509_8668676.png "屏幕截图")

https://blog.csdn.net/weixin_46308081/article/details/118607011
![输入图片说明](https://foruda.gitee.com/images/1670661280354279442/1d481b6f_8668676.png "屏幕截图")


现在可以跑起来了，跑个一分多钟，然后卡住了，但至少之前挂掉的那个问题暂时解决了
![](https://foruda.gitee.com/images/1670663851653354454/41677116_8668676.png "屏幕截图")

似乎是这句代码出了问题
![输入图片说明](https://foruda.gitee.com/images/1670663970379322614/e61733cd_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1670664999907111523/7d6183a0_8668676.png "屏幕截图")


加了下终端打印，发现之前还是运行到了点五点六点七的，是OK的
![输入图片说明](https://foruda.gitee.com/images/1670676735197126588/7ef50401_8668676.png "屏幕截图")
这里的点五不同点在于没有顺序出现点一 二三四，直接出现点五，是不是因为这个挂掉的，程序执行顺序出问题了？可能那个时候CoplaneLine_count_vector还没有值，导致挂了
![输入图片说明](https://foruda.gitee.com/images/1670676710285699886/8886f4ee_8668676.png "屏幕截图")
![](https://foruda.gitee.com/images/1670677134735042629/2f55dd9c_8668676.png "屏幕截图")


我加了点0的打印之后可以看出问题了，前面的两处循环没有进行，所以直接到了点五这里。CoplaneLine_count_vector肯定没值，挂掉也正常。
![输入图片说明](https://foruda.gitee.com/images/1670677919862694564/da3e8cb2_8668676.png "屏幕截图")

说明根本没有观测次数大于8的线嘛，这种情况下，应该后面的就不执行了，这个时候也不存在共面线，这个情况需要处理下，那么ceres右后叶不执行了。
![](https://foruda.gitee.com/images/1670678004581350151/3e5a1a28_8668676.png "屏幕截图")

刚刚发现我这块的代码是注释掉的，等于我的残差没有加到ceres里面
![输入图片说明](https://foruda.gitee.com/images/1670678860573091398/717433bb_8668676.png "屏幕截图")


现在把没有共面线的逻辑也加上，然后ceres的添加的注释去掉，可以完整跑完了，也就是加上我的共面线残差之后可以完整跑完，而且位姿没有发散
![输入图片说明](https://foruda.gitee.com/images/1670679679016448231/1d4bacc3_8668676.png "屏幕截图")


RMSE相比于原来的SLC-VIO真的提升了！！！！！！！！！！！！！！！！！在刚才跑的V2_03_difficult数据集上,我改之后的RMSE是22厘米，原本的SLC-VIO跑的RMSE是24厘米！！！！！！这还是我写的一个逻辑比较简单的共面线判断！！！！！vins原本的RMSE是27厘米。
![](https://foruda.gitee.com/images/1670679993114635011/219b87a7_8668676.png "屏幕截图")

跑MH_04_difficult也跑完了，RMSE是39.9，比原来的SLC-VIO的39.3还差了，比原始的vins也差。
![输入图片说明](https://foruda.gitee.com/images/1670720898402142658/b3e7c669_8668676.png "屏幕截图")

MH_03也跑完了，RMSE是13.2，比原本的SLC-VIO的13.6要低，比vins原本的RMSE23厘米也要低
![输入图片说明](https://foruda.gitee.com/images/1670722374865443027/137e0ef8_8668676.png "屏幕截图")


MH_02也完整跑完了，RMSE是19.7，比SLAC-VIO原本的19.9要好些，但是比vins原本的18要差些。
![输入图片说明](https://foruda.gitee.com/images/1670732935539522217/f78ebef6_8668676.png "屏幕截图")


V1_03也完整跑完了,RMSE是14.8，比原始的SLC-VIO的18要好！！！！当然比vins原本的18厘米要差。
![输入图片说明](https://foruda.gitee.com/images/1670734274854331265/504fe2f7_8668676.png "屏幕截图")

V1_01完整跑完，RMSE是7厘米，比原始的SLC-VIO的6厘米差些，但是比vins的10厘米好些
![输入图片说明](https://foruda.gitee.com/images/1670735811632651840/225c9cf2_8668676.png "屏幕截图")

V1_02也完整跑完,RMSE是7.4，比原始SLC-VIO的RMSE6厘米大，但是比vins原始的10厘米小。
![](https://foruda.gitee.com/images/1670736663001721848/d919de31_8668676.png "屏幕截图")

V2_01也跑完了,RMSE是10.1，比SLC-VIO的10.2要好些，比vins的12厘米也要好些
![](https://foruda.gitee.com/images/1670737596966743856/9361ec1c_8668676.png "屏幕截图")

V2_02也跑完了，RMSE是7.9厘米，比SLC-VIO原始的9.5厘米提升不少，在之前V1_01 V1_2反而比SLC-VIO差我觉得可能是那两个数据集上曼哈顿世界估计的旋转不对，因为受初始的视角影响，曼哈顿世界估计不对，这个V2_02结构线方向和真实的曼哈顿世界方向就是一致，这样跑下来就相比于SLC-VIO有较为明显的提升。
![输入图片说明](https://foruda.gitee.com/images/1670738751316574913/b39144e4_8668676.png "屏幕截图")


MH_05也完整跑完了，RMSE是1.8米，比SLC-VIO原本的1.53米要大。比vins原本的19厘米也要大。
![输入图片说明](https://foruda.gitee.com/images/1670740020282858757/14daf4f4_8668676.png "屏幕截图")

MH_01也完整跑完了跑了，RMSE是25.78,SLC-VIO的RMSE是25.76，居然还差了一点点，原始vins的RMSE是24
![输入图片说明](https://foruda.gitee.com/images/1670745294254949594/17a2378f_8668676.png "屏幕截图")


我把雅可比的计算逻辑再完善了一下，在MH_01上RMSE居然还降低了
![输入图片说明](https://foruda.gitee.com/images/1670754355036575219/c61343e2_8668676.png "屏幕截图")


但是跑V1_01有效果了，RMSE降低到6.49厘米，之前是7厘米
在v1_02上也RMSE增大了，之前是7.4厘米，现在7.5厘米，我怀疑我是不是改错了，负一和一是不是弄反了。还是应该说就是一，不是负一。仔细推了下感觉没什么错啊。
![输入图片说明](https://foruda.gitee.com/images/1670757866770287631/0b4c31e7_8668676.png "屏幕截图")
在V2_03上也比我雅可比没有改的时候差些，RMSE是24.0,之前雅可比没改的时候是22，原始的SLC-VIO是24.9

但是在V2_01上却有大幅度提升！！！！
![输入图片说明](https://foruda.gitee.com/images/1670761251355857245/e6874aa7_8668676.png "屏幕截图")

这是11个数据集都跑完的结果，可以看到MH_05倒是变正常了许多，所以我感觉某种意义上讲我的雅可比应该是改对了的
![输入图片说明](https://foruda.gitee.com/images/1670769066705160257/7780a315_8668676.png "屏幕截图")

总体这么雅可比改了之后，和原有SLC-VIO的RMSE相比，有5个RMSE是更低的，跟vins原始的RMSE相比，有6个比vins原始的要低。


2022.12.15
我把共面线的显示弄出来了，可以发现我共面线提取得其实不太对，这或许可以解释为什么最后优化结构有的好有的坏了。
确实把提取结果可视化显示出来还是很有必要的。
![输入图片说明](https://foruda.gitee.com/images/1671117368122203076/20357c84_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671117372739484865/a3715b34_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671117378637692136/8b94e411_8668676.png "屏幕截图")


也可能是我赋值错了。
我需要重新理清楚，特征管理器里面那几个类的含义及关系。
![输入图片说明](https://foruda.gitee.com/images/1671247484241765699/10c70fd3_8668676.png "屏幕截图")

问题可能出自于，这是对整个线集合的颜色赋值，不是对单个线的颜色赋值。Structural_lines对应的是一个集合不是单个的线。
![](https://foruda.gitee.com/images/1671251017553421091/2b67a124_8668676.png "屏幕截图")

要显示不同颜色的线，要么自己另外再单独发一个线话题，我觉得可以这样子。颜色不同，还可以粗一些。


现在共面线的显示比较OK了，不再是所有线都是的了，确实是有区别的。我选出的好像都是水平面共面的线。
![输入图片说明](https://foruda.gitee.com/images/1671268380671507583/1c1c9e20_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1671280937292665026/da47ddd2_8668676.png "屏幕截图")

共面线似乎总共可能有六种情况。

要不我们暂时取三种来弄吧？


我觉得这种是提取得出一个矩形面的
![输入图片说明](https://foruda.gitee.com/images/1671280898041931274/eb052ce8_8668676.png "屏幕截图")


每个方向都选出一种，就选第一个参数进行对比，这样算是挑出三种。


改变量名称不用心态炸，可以一个一个地改嘛。这样就不会乱了。

https://blog.csdn.net/wangfan110/article/details/118336751
![输入图片说明](https://foruda.gitee.com/images/1671331533179304125/522ef568_8668676.png "屏幕截图")



加了三个方向的共面线残差，MH_02完整跑完了。RMSE是17.7，比之前一个方向的共面线残差17.4还差点了，但是依旧比vins好。也比SLC-VIO好。
![输入图片说明](https://foruda.gitee.com/images/1671341698383892545/84a89b2a_8668676.png "屏幕截图")

V2_02完整跑完，在V2_02上RMSE居然增大到14了！！！！
![](https://foruda.gitee.com/images/1671342547872759122/d8191350_8668676.png "屏幕截图")

euroc的11个数据集都完整跑完了，简直了，特别是MH_05，简直了，RMSE没有再说达到米级。
7个比之前只有一个方向的共面线残差的RMSE要有提升，5个比原本的SLC-VIO的RMSE要低，有6个比vins-fusion原本的RMSE要低，总体我的感觉就是，比较明显的一点，三个方向的共面线残差约束比一个方向的共面线残差约束是有提升的，在大部分数据集上都有提升。某种程度上可能也说明我的新加的另两个方向的共面线残差应该没有加错。特别是在MH_05数据集上，之前SLC-VIO的RMSE都是一点多米，哪怕加了一根方向的共面线残差也是的，现在我加上三个方向的共面线残差之后一下子降低到37厘米，虽然比vins原本的RMSE要低一些，但确实相比于之前的SLC-VIO好太多了，说明我的三个方向的共面线残差是起作用了的！！！！
![输入图片说明](https://foruda.gitee.com/images/1671350019360021199/19e83ad5_8668676.png "屏幕截图")

把共面线六种情况里的三种情况的共面线残差都加上了(也就是三种方向的线的曼哈顿世界的交点坐标的a_l比较是否共面，暂时不比较b_l，也就是这三种情况的共面线暂时没加)，也就是在原有基础上再加了两种共面线残差。把euroc的11个数据集都完整跑完了，结果更新在readme里了，其中在7数据集上个比之前只有一个方向的共面线残差的RMSE要有提升，5个比原本的SLC-VIO的RMSE要低，有6个比vins-fusion原本的RMSE要低，总体我的感觉就是，比较明显的一点，加上三个方向的共面线残差约束比只加一个方向的共面线残差约束是有提升的，在大部分数据集上都有提升。某种程度上可能也说明我的新加的另两个方向的共面线残差应该没有加错。特别是在MH_05数据集上，之前SLC-VIO的RMSE都是一点多米，哪怕加了一个方向的共面线残差也是RMSE一米多，现在我加上三个方向的共面线残差之后一下子RMSE降低到37厘米，虽然比vins原本的RMSE要差一些，但确实相比于之前的SLC-VIO好太多了，说明我的三个方向的共面线残差是起作用了的！！！！


SLC-VIO在V1_02和V1_03上，曼哈顿世界的旋转都不对，但是V1_02上RMSE有提升但是V1_03上RMSE是下降，是不是跟旋转没有关系？


V1_03跳过开头20秒之后，曼哈顿世界的旋转和特征点对得上了
![输入图片说明](https://foruda.gitee.com/images/1671453240381352681/b4d83095_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671453299832805920/f420026c_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671453449985793371/f46c9abc_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671453520883461021/05338a13_8668676.png "屏幕截图")

确实这么弄后V1_03的RMSE降低不少，18降低到12了！！！！虽然比Vins原本的11厘米差但是感觉也相当可以了。
![](https://foruda.gitee.com/images/1671453634921957205/02d6190b_8668676.png "屏幕截图")


可能运动越剧烈的，观测次数大于8的线就比较少，所以这个条件是不是可以降低一些

降低这个观测次数条件再跑感觉没什么改善。
![输入图片说明](https://foruda.gitee.com/images/1671454505711840048/c8783e2a_8668676.png "屏幕截图")


![输入图片说明](https://foruda.gitee.com/images/1671455593598661990/1dc4b982_8668676.png "屏幕截图")
从20秒处开始运行，V1_02数据集上居然开始飘了。
![](https://foruda.gitee.com/images/1671455647208319297/ba02a7f2_8668676.png "屏幕截图")


我加的不同方向的共面线有效果，确实是不同方向的。
![输入图片说明](https://foruda.gitee.com/images/1671461031164019936/738fbe60_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1671461106231017152/e0c8cd26_8668676.png "屏幕截图")