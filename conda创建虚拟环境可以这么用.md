conda创建虚拟环境可以这么用

```
conda create -n yolov5 python=3.8 
conda activate yolov5 # 激活虚拟环境yolov5
```

https://mp.weixin.qq.com/s/VVoCcAL-82VYZFzN4BDCog

![输入图片说明](https://foruda.gitee.com/images/1687429421276210565/49aba3f1_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1687490922447694061/805bb739_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1687490942891808746/fad6d97c_8668676.png "屏幕截图")

https://blog.csdn.net/xiaocuicui520/article/details/127589682
![输入图片说明](https://foruda.gitee.com/images/1687493862968659086/33e42896_8668676.png "屏幕截图")

```
conda create -n YOLO5 python=3.7  #python3.7改成自己python的版本
conda activate YOLO5 #如果想退出YOLO环境输入：conda deactivate
```

这是我第一次用conda创建成虚拟环境，昨天python=3.8没有建成，是不是得系统里有的python版本才行啊
![输入图片说明](https://foruda.gitee.com/images/1687579361072150336/e0908b68_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1687579377788740096/30db781f_8668676.png "屏幕截图")

```
(base) wsh@ubuntu:~$ conda create -n lebalimg python=3.7
Retrieving notices: ...working... done
Collecting package metadata (current_repodata.json): done
Solving environment: failed with repodata from current_repodata.json, will retry with next repodata source.
Collecting package metadata (repodata.json): done
Solving environment: done


==> WARNING: A newer version of conda exists. <==
  current version: 23.3.1
  latest version: 23.5.0

Please update conda by running

    $ conda update -n base -c defaults conda

Or to minimize the number of packages updated during conda update use

     conda install conda=23.5.0



## Package Plan ##

  environment location: /home/wsh/anaconda3/envs/lebalimg

  added / updated specs:
    - python=3.7


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    ca-certificates-2023.05.30 |       h06a4308_0         120 KB
    certifi-2022.12.7          |   py37h06a4308_0         150 KB
    libffi-3.4.4               |       h6a678d5_0         142 KB
    openssl-1.1.1u             |       h7f8727e_0         3.7 MB
    pip-22.3.1                 |   py37h06a4308_0         2.7 MB
    python-3.7.16              |       h7a1cb2a_0        44.8 MB
    setuptools-65.6.3          |   py37h06a4308_0         1.1 MB
    sqlite-3.41.2              |       h5eee18b_0         1.2 MB
    wheel-0.38.4               |   py37h06a4308_0          63 KB
    xz-5.4.2                   |       h5eee18b_0         642 KB
    ------------------------------------------------------------
                                           Total:        54.6 MB

The following NEW packages will be INSTALLED:

  _libgcc_mutex      pkgs/main/linux-64::_libgcc_mutex-0.1-main 
  _openmp_mutex      pkgs/main/linux-64::_openmp_mutex-5.1-1_gnu 
  ca-certificates    pkgs/main/linux-64::ca-certificates-2023.05.30-h06a4308_0 
  certifi            pkgs/main/linux-64::certifi-2022.12.7-py37h06a4308_0 
  ld_impl_linux-64   pkgs/main/linux-64::ld_impl_linux-64-2.38-h1181459_1 
  libffi             pkgs/main/linux-64::libffi-3.4.4-h6a678d5_0 
  libgcc-ng          pkgs/main/linux-64::libgcc-ng-11.2.0-h1234567_1 
  libgomp            pkgs/main/linux-64::libgomp-11.2.0-h1234567_1 
  libstdcxx-ng       pkgs/main/linux-64::libstdcxx-ng-11.2.0-h1234567_1 
  ncurses            pkgs/main/linux-64::ncurses-6.4-h6a678d5_0 
  openssl            pkgs/main/linux-64::openssl-1.1.1u-h7f8727e_0 
  pip                pkgs/main/linux-64::pip-22.3.1-py37h06a4308_0 
  python             pkgs/main/linux-64::python-3.7.16-h7a1cb2a_0 
  readline           pkgs/main/linux-64::readline-8.2-h5eee18b_0 
  setuptools         pkgs/main/linux-64::setuptools-65.6.3-py37h06a4308_0 
  sqlite             pkgs/main/linux-64::sqlite-3.41.2-h5eee18b_0 
  tk                 pkgs/main/linux-64::tk-8.6.12-h1ccaba5_0 
  wheel              pkgs/main/linux-64::wheel-0.38.4-py37h06a4308_0 
  xz                 pkgs/main/linux-64::xz-5.4.2-h5eee18b_0 
  zlib               pkgs/main/linux-64::zlib-1.2.13-h5eee18b_0 


Proceed ([y]/n)? y


Downloading and Extracting Packages
                                                                                
Preparing transaction: done                                                     
Verifying transaction: done                                                     
Executing transaction: done                                                     
#                                                                               
# To activate this environment, use                                             
#                                                                               
#     $ conda activate lebalimg                                                 
#                                                                               
# To deactivate an active environment, use                                      
#
#     $ conda deactivate

(base) wsh@ubuntu:~$ conda activate lebalimg
(lebalimg) wsh@ubuntu:~$ ls
anaconda3                            Pictures
commander                            Public
Desktop                              PX4-Autopilot
Documents                            Robowork_ws
Downloads                            snap
examples.desktop                     snap_delete
install_geographiclib_datasets.sh    Templates
install_geographiclib_datasets.sh.1  ubuntu_sim_ros_melodic.sh
labelImg                             Videos
Music                                yolov5
nlopt                                zsh_hi
NumberNet-1.1                        zsh_history

```


进入和退出对应虚拟环境用下面命令就可以了
```
# To activate this environment, use                                             
#                                                                               
#     $ conda activate lebalimg                                                 
#                                                                               
# To deactivate an active environment, use                                      
#
#     $ conda deactivate
```




![输入图片说明](https://foruda.gitee.com/images/1691654131857161760/3a556cc8_8668676.png "屏幕截图")
我试了下直接这样后面不跟python版本也可以
![输入图片说明](https://foruda.gitee.com/images/1691654454386033356/e59d6732_8668676.png "屏幕截图")