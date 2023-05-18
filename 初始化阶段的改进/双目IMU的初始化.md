双目IMU的初始化

我自己首先推一下双目IMU的初始化吧，往上似乎都是单目IMU的

双目IMU应该是静态初始化就可以了。不用移动，但是不移动也可以构成重投影误差对吧，因为是双目。已知双目外参了，也就是相对位姿了，那可以直接进行三角化，得到特征点的3D位置，那这里面还有优化么？我看代码里面还是有Pnp的

看代码很清晰，先三角化，再滑窗优化，只是这里的滑窗大小和总帧数是一样的。初始化确实就是先凑满一个滑窗的数据然后开始滑窗~


初始化完成就可以看到那句熟悉的代码  inilllll finish。

这是vins-fusion里面双目IMU的初始化代码
https://www.codenong.com/cs106471575/
![输入图片说明](https://foruda.gitee.com/images/1677381151487118588/94bd8df1_8668676.png "屏幕截图")


而且我发现SLC-VIO里面做了点线联合初始化，初始化代码里面加上了线的三角化和线的优化，真的是越来越佩服这个SLC-VIO的作者，功力很深厚啊。
![输入图片说明](https://foruda.gitee.com/images/1677382503632376839/0eb748f5_8668676.png "屏幕截图")


这是SLC-VIO初始化部分的代码，曼哈顿世界的初始化也写里面了可以看到，毕竟曼哈顿世界不初始化，也没有结构线一说啊。

```
    //从这里开始去估算位姿等操作
    if (solver_flag == INITIAL)
    {
        

        // stereo + IMU initilization
        if(STEREO && USE_IMU)
        {   cout<<" Start triangulate frame_count "<<frame_count<<endl;
	  
            f_manager.initFramePoseByPnP(frame_count, Ps, Rs, tic, ric);
	    f_manager.triangulate(frame_count, Ps, Rs, tic, ric);
            
	    if(ready_use_line)
	    {
	      //得到Rws的初始值
	     //判断是否有新的Rws
	      //调整每帧的Rcs朝向（表示对结构化场景的观测），与Rws保持一致
	      get_start_frame_in_world(frame_count);
//  	      f_manager.triangulateLine_from_point(Ps, tic, ric, Rws, Which_Rws, Rws_state, line_on_point);
	      f_manager.triangulateLine(Ps, tic, ric, Rws, Which_Rws, Rws_state);
	      //线的三角化
	    }

	
	     
	    if (frame_count == WINDOW_SIZE)
            {  
                map<double, ImageFrame>::iterator frame_it;
                int i = 0;
                for (frame_it = all_image_frame.begin(); frame_it != all_image_frame.end(); frame_it++)
                {
                    frame_it->second.R = Rs[i];
                    frame_it->second.T = Ps[i];
                    i++;
                }//写入窗口中各帧的位姿
                
                solveGyroscopeBias(all_image_frame, Bgs); 
		//求解陀螺仪的bias
		
                for (int i = 0; i <= WINDOW_SIZE; i++)
                {
                    pre_integrations[i]->repropagate(Vector3d::Zero(), Bgs[i]);
                }//重新计算预积分
              
		
// 		onlyLineOpt();
	 if(if_use_line)
	 {
	   onlyStructuralLineOpt();
// 		visual_Rws();
// 	       if(1)
// 		{
// 		   std_msgs::Header header_;
//                     header_.frame_id = "world";
//                     header_.stamp = ros::Time(header);
// 		    
// 		cv::waitKey(0);
// 		pub_Lines_change(*this, header_);
// 		cout<<"waitting to go on next step"<<endl;
// 		cv::waitKey(0);
// 		}
		
	   optWithStructuralLine();
	
// 		 if(1)
// 		{
// 		   std_msgs::Header header_;
//                     header_.frame_id = "world";
//                     header_.stamp = ros::Time(header);
// 		    
// 		cv::waitKey(0);
// 		pub_Lines_change(*this, header_);
// 		cout<<"waitting to go on next step"<<endl;
// 		cv::waitKey(0);
// 		}
	  }
	  else
	   optimization();

// 	     visual_Rws();
		
          
		
// 		optimization();
		solver_flag = NON_LINEAR;
                slideWindow();
		//后边是否应该有外点的拒绝
		ROS_INFO("Initialization finish!");
            }
        }

     
       ROS_DEBUG("check_Sframe_between_camera before initial ");
        check_Sframe_between_camera();
	
        if(frame_count < WINDOW_SIZE)
        {
            frame_count++;
            int prev_frame = frame_count - 1;
            Ps[frame_count] = Ps[prev_frame];
            Vs[frame_count] = Vs[prev_frame];
            Rs[frame_count] = Rs[prev_frame];
            Bas[frame_count] = Bas[prev_frame];
            Bgs[frame_count] = Bgs[prev_frame];
        }

    }
```



我看初始化调用的优化函数和普通滑窗优化时候调用的优化函数是一个优化函数，那这样看来都是一样的啊，没有太多可说的。。。只能说简单叙述一下初始化的过程。

可能也有边缘化，这种就需要应对一直静止不动的情形，那个边缘化的时候。

它这相当于一次静止的滑窗，滑窗没有移动，所以本质就等于对所有的进行了一次优化，选取的帧数就等于滑窗的大小。


ready_use_line  是指进行曼哈顿世界初始化，已经初始化加入线的三角化

if_use_line  指初始化加入线的优化！！！！

有个疑问我中途加入结构线，曼哈顿世界初始化是什么时候进行的

代码里有两处调用了曼哈顿世界初始化的函数
![输入图片说明](https://foruda.gitee.com/images/1677384456388805804/5ba5f90d_8668676.png "屏幕截图")


点是先pnp,再三角化，线是直接三角化，最后优化。感觉和平常的滑窗优化过程一样啊！！！！！！！

只是平常滑窗，位姿初始值变为IMU提供，再三角化，没有IMU的话还是先pnp再三角化，再优化！！！！！！

真正看代码就有意思了


那初始化的时候修正重力向量那些是在哪里弄的。


还有，pnp，运行一次就够了对吧，线的三角化也可以用点pnp的结果呀对吧，因为反正pnp已经得到相机位姿了嘛。所以不用单独对线再弄一次pnp。

地大21年那个点线SLAM，应该是对这个Pnp还单独做了改进！！！！现在这个思路可以理得比较清晰一些。

单纯双目的初始化居然还调用了两次优化函数，每次优化一次最后再总的优化一次。
https://www.codenong.com/cs106471575/
![输入图片说明](https://foruda.gitee.com/images/1677390039426493021/f48acf5a_8668676.png "屏幕截图")

https://blog.csdn.net/iwanderu/article/details/104672579
![输入图片说明](https://foruda.gitee.com/images/1684250526210089937/297762c3_8668676.png "屏幕截图")


看看Vins-fusion课程里面讲初始化的部分。



![输入图片说明](https://foruda.gitee.com/images/1684294959785528556/0dbc30eb_8668676.png "屏幕截图")

这里应该是确定一帧位姿态，也就是世界系的代码，双目IMU的时候，这个有个缺点，那就是一旦初始状态不是0，可能导致初始化失败。导致位姿发散。
这个课讲这块的时候，也说了一开始是静止的时候，这么去估计重力和横滚俯仰，是离真值比较近的，那就好说了，确实如果初始时候就有个加速度，它的方法就估计不准确了。
他也说了vins-mono没有这么做，vins-mono的初始化更复杂一点。
所以双目IMU的话，重力方向在第一帧这里做了，尺度靠双目，陀螺仪偏置会专门弄一下。初始速度估计也是靠双目了。那我们可以在重力方向这块优化一下。尺度这块可以优化。
而且就算仅有双目模式的情况下，也可以进行世界系的对齐。
![输入图片说明](https://foruda.gitee.com/images/1684295066285741231/bc71d5dc_8668676.png "屏幕截图")

他也说双目IMU的初始化比单目IMU的要简单很多。

确实双目IMU初始化不需要估计尺度了！！！
![输入图片说明](https://foruda.gitee.com/images/1684327084330324098/a30b11f2_8668676.png "屏幕截图")


双目IMU初始化，静止初始化的时候就有尺度  速度 信息了，不用再估计   重力方向  陀螺仪偏置需要估计

那确实好理解了


跑双目IMU的时候确实会初始化第一帧IMU的位姿
![输入图片说明](https://foruda.gitee.com/images/1684345007931537271/5d275466_8668676.png "屏幕截图")

其实vins的终端有打印估计出的陀螺仪的零偏！！！！跑双目IMU时
![输入图片说明](https://foruda.gitee.com/images/1684378049558867097/2e0c2e60_8668676.png "屏幕截图")