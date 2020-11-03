# VMwareのインストール
基本的には以下のサイトに従って実行すれば良い.  
https://qiita.com/iwa_gino/items/11aaffa9e49f2fc423d0

# ubuntuのインストール
以下のサイトからUbuntu18.04のISOイメージファイルをダウンロードする.  
https://www.ubuntulinux.jp/products/JA-Localized/download

再び以下のサイトに戻って, 2のUbuntuのインストールに従って実行する.  
https://qiita.com/iwa_gino/items/11aaffa9e49f2fc423d0

# ROSの環境構築
以下のサイトを見ながらROSのインストールを行う.  
http://wiki.ros.org/melodic/Installation/Ubuntu

サイト内で必要なコマンドのみここでは抜粋した. 基本的にはこの通りターミナルに打っていけばインストール出来る.  

## Step1
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

## Step2
```
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```

## Step3
```
sudo apt update
```

## Step4
```
sudo apt install ros-melodic-desktop-full
```

## Step5
```
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## Step6
```
source /opt/ros/melodic/setup.bash
```

## Step7
```
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
```

## Step8
```
sudo apt install python-rosdep
```

## Step9
```
rosdep update
```

## Step10
```
sudo rosdep init
```

# ROSの動作確認
以下のコマンドを順に打ってROSの動作確認を行う

## Step1
```
roscore
```

## Step2
別のターミナルを開いて以下を実行

```
rosrun turtlesim turtlesim_node
```
## Step3
別のターミナルを開いて以下を実行

```
rosrun turtlesim turtle_teleop_key
```

テンキーで適当に動かせればOK