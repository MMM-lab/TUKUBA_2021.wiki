###### tags:`software/px4`

# 9/26時点でのpx4とnavigatio stackの動かし方(要修正)

## 1
MMM_px4にて以下のコマンドを実行してgazoboを立ち上げる

source Tools/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default  
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)  
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/sitl_gazebo  
roslaunch px4 mavros_posix_sitl.launch vehicle:=r1_rover

## 2
新しくターミナルを開いて, workspaceにて以下のコマンドを実行

source devel/setup.bash  
rosrun px4_interface odom_publisher    
rosrun px4_interface offb_node   

# 3
再び新しくターミナルを開いて, MMM_px4にて以下を実行

source Tools/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default  
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)  
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/sitl_gazebo  

MMM_px4/launchにて以下を実行

roslaunch move_base.launch 

# 4
再び新しくターミナルを開いて, rvizを立ち上げて, 適当に2D Nav Goalを実行

# v2
roslaunch px4 mavros_posix_sitl.launch vehicle:=r1_rover  
pxh> commander arm  
roslaunch move_base.launch  
rosrun px4_interface odom_publisher  
rosrun mavros mavsys mode -c OFFBOARD  

