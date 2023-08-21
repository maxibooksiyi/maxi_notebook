
AirVO的作者叫我debug一下代码
搜了下应该还是用gdb
https://zhuanlan.zhihu.com/p/524708138?utm_id=0

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/525b8dc1-302d-47dd-b9bd-6bdeaa9f8948)

应该是把这个改为debug吧？
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/7332f721-1af9-47ef-b33d-43b551e4f690)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/0c000ef3-44aa-4522-960a-21d1daa86718)

改为debug后重新编译AirVO,再运行roslaunch air_vo euroc.launch ，似乎还是一样，没有多显示什么，是不是还要改下launch文件？
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/fb513506-10b7-4cb4-8ee9-b7347378d247)

https://blog.csdn.net/qq_42286607/article/details/124433957?utm_medium=distribute.pc_relevant.none-task-blog-2~default~baidujs_baidulandingword~default-4-124433957-blog-127882433.235^v38^pc_relevant_sort_base1&spm=1001.2101.3001.4242.3&utm_relevant_index=7
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/ed7a9140-b391-44b5-b4ac-9ed6023c59ab)

改成这样还是一个样
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/e605cb39-86d0-4d07-a3f3-0969bc440b40)

https://blog.csdn.net/qq_34761779/article/details/129465690
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/a6876f52-6bdc-4517-8f9b-7bfecaad1c54)

按照上面的改了下launch文件，再启动就有了   也就是添加
```
catkin_make -DCMAKE_BUILD_TYPE=Debug
```
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/2736c5d1-ff19-4f3b-99ae-cadd5a448ddb)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/cfcf5b1e-fe12-4680-bab1-6878408ef284)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/ce5602b7-3488-4596-a950-bf2d2019356e)

![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/c638b729-4404-4d4d-8846-5a2df93689e1)

起euros_ros_gbd.launch时
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/9edc58de-7af6-4b2d-9db0-9e8a82c6ea63)
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/465e1099-f072-41de-8988-1cbb6b11bffb)

```
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/aarch64-linux-gnu/libthread_db.so.1".
config_file = /home/nvidia/AirVO_ws/src/AirVO/configs/configs_euroc.yaml
path = /home/nvidia/MH_01_easy/mav0/cam0/data

Program received signal SIGSEGV, Segmentation fault.
0x0000fffff6ef9d14 in cv::initUndistortRectifyMap(cv::_InputArray const&, cv::_I--Type <RET> for more, q to quit, c to continue without paging--
nputArray const&, cv::_InputArray const&, cv::_InputArray const&, cv::Size_<int>, int, cv::_OutputArray const&, cv::_OutputArray const&) ()
   from /lib/aarch64-linux-gnu/libopencv_calib3d.so.4.2
(gdb) where
#0  0x0000fffff6ef9d14 in cv::initUndistortRectifyMap(cv::_InputArray const&, cv::_InputArray const&, cv::_InputArray const&, cv::_InputArray const&, cv::Size_<int>, int, cv::_OutputArray const&, cv::_OutputArray const&) ()
   from /lib/aarch64-linux-gnu/libopencv_calib3d.so.4.2
#1  0x0000fffff7b35004 in Camera::Camera (this=0xaaaaab754260, 
    camera_file="/home/nvidia/AirVO_ws/src/AirVO/configs/euroc.yaml")
    at /home/nvidia/AirVO_ws/src/AirVO/src/camera.cc:53
#2  0x0000fffff7c5f710 in MapBuilder::MapBuilder (this=0xffffffffe160, 
    configs=...) at /home/nvidia/AirVO_ws/src/AirVO/src/map_builder.cc:23
#3  0x0000aaaaaaab53f0 in main (argc=1, argv=0xffffffffe968)
    at /home/nvidia/AirVO_ws/src/AirVO/main.cpp:25
(gdb)
```
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/1daaec40-37ab-4a98-baca-030137776379)


我叫chatgpt帮我分析一下这个gdb打印信息
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/b52d962e-33ef-4dc2-a161-eb5620ac0436)

AirVO作者认为可能是这里导致的报错，难道是我的dataroot不对？
![图片](https://github.com/maxibooksiyi/maxi_notebook/assets/26154520/d4aee416-9a09-4e74-86d2-f4c501d4af97)







