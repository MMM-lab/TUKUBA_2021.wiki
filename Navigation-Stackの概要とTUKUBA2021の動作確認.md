# Navigatio Stackの概要
以下のサイト達が非常に有用. 基本的な押さえておくべきポイントが記されている.

[1] https://qiita.com/MoriKen/items/0b75ab291ab0d95c37c2  
[2] https://daily-tech.hatenablog.com/entry/2017/02/10/074925

# TUKUBA2021のNavigation Stackの動作確認
以下の手順で動作確認を行う.

## gazeboを立ち上げる
https://github.com/MMM-lab/TUKUBA_2021/blob/2D-Navigation_Stack/workspace/src/2D_Navigation_Stack/launch/wheel_robot.launch

```
roslaunch 2D_Navigation_Stack wheel_robot.launch
```
![Screenshot from 2020-10-31 06-56-18](https://user-images.githubusercontent.com/52307432/97781317-cf97a680-1bcd-11eb-8b67-26ee9b17ecfd.png)

Insetで特定の世界をgazebo領域に出現させる.

![Screenshot from 2020-10-31 07-02-39](https://user-images.githubusercontent.com/52307432/97781318-d0c8d380-1bcd-11eb-9642-9f1229961b3f.png)

## rvizを立ち上げる
https://github.com/MMM-lab/TUKUBA_2021/blob/2D-Navigation_Stack/workspace/src/2D_Navigation_Stack/launch/wheel_robot_nav.launch
```
roslaunch 2D_Navigation_Stack wheel_robot_nav.launch
```

![Screenshot from 2020-10-31 07-03-15](https://user-images.githubusercontent.com/52307432/97781320-d1616a00-1bcd-11eb-8965-3148a702f7c6.png)

## 2D Nav Goalでgoalを指定して動かしてみる
![Screenshot from 2020-10-31 07-04-12](https://user-images.githubusercontent.com/52307432/97781321-d1fa0080-1bcd-11eb-8f55-f8ede5835faa.png)