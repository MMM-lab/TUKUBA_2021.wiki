###### tags:`software/ros`

# Hector SLAM
https://github.com/NickL77/RPLidar_Hector_SLAM
をsrcディレクトリ下にgit cloneする.

ubuntu@ubiquityrobot.local

## パッケージ削除方法と手順
$ cd ~/catkin_ws
$ rm -rf src/my_hello
$ rm -rf build devel
$ catkin_make
$ source /opt/ros/kinetic/setup.bash

## Swap領域の割り当て方法
https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04

## Swap領域を確保すべき理由
メモリ不足により「内部コンパイラエラー」が発生し、コンパイルが失敗する可能性が非常に高いです。これをすばやく修正するには、Piにスワップスペースを追加して再コンパイルします。
http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi

## rqt_graph
rosrun rqt_graph rqt_graph

![](https://i.imgur.com/c41Fc3W.jpg)

export ROS_PACKAGE_PATH=~/catkin_ws/src/tutorials:$ROS_PACKAGE_PATH 

$ sudo apt-get qt4-default

sudo apt install qt4-default