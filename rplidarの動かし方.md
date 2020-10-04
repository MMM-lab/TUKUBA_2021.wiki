###### tags:`software/hardware`

# rplidarの動かし方

https://qiita.com/ReoNagai/items/b5f54ca57d052e2a184d
http://wiki.ros.org/rplidar

無事動かせた!!!

sudo apt-get install ros-kinetic-rplidar-ros
cd ~/catkin_ws/src
git clone https://github.com/robopeak/rplidar_ros.git
cd ~/catkin_ws
catkin_make
source ~/catkin_ws/devel/setup.bash

次にUSB接続でRasberry Piに接続
接続したUSBに読み書きの権限を与える
その際どのデバイスに権限を与えるかを調べるために以下のコマンドを実行
ls -l /dev |grep ttyUSB
確認できたらそのUSBに対して権限を与えるため以下のコマンドを実行
sudo chmod 666 /dev/ttyUSB0
ここでttyUSB0は実際に確認できたUSBの名前に変更すること
source /opt/ros/kinetic/setup.bash
roslaunch rplidar_ros view_rplidar.launch

これでrvizに部屋の様子が描画される

更に生のデータ(距離, 方位角)を取得する
別のターミナルを開いて以下を実行
roslaunch rplidar_ros rplidar.launch
更に別のターミナルを開いて以下を実行
rosrun rplidar_ros rplidarNodeClient

すると生のデータが取得出来ることが分かる.

どうゆうトピックが受信されているのかを確認するために以下のコマンドを実行

rostopic list

更にscanデータの型を知るために以下を実行
rostopic echo /scan

https://qiita.com/PINTO/items/9aa737c284dc4e8212f1

![](https://files.slack.com/files-pri/TQ366AYHE-F013BGTR26T/ios__________.jpg)

https://github.com/robopeak/rplidar_ros