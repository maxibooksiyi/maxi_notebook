关于ready_use_line和if_use_line的进一步解读

![输入图片说明](https://foruda.gitee.com/images/1677734493005596735/b284489e_8668676.png "屏幕截图")
在SLC-VIO的初始化代码可以明显感受到两者作用的区别，一个是是否进行曼哈顿世界的初始化，一个是是否在后端优化加入共面线残差。所以也可以解释改为ready_use_line = true; if_use_line = false; 跑也是可以的
![输入图片说明](https://foruda.gitee.com/images/1677734456444184673/8198f23c_8668676.png "屏幕截图")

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
