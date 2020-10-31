# git pullした後の実行手順

## 特定のbranchの情報をpullする(remoteの最新情報をlocalに反映させる)

git pull origin 特定のbranch名

ex)
```
git pull origin main
```

## workspace下に移動して以下のコマンドを実行

```
catkin_make
```
```
source devel/setup.bash
```

以下はROSを動かす場合の追加手順
## ROSを起動する
```
roscore
```
特定のパッケージのlaunchファイルを実行する  

roslaunch パッケージ名 launch名

ex)
```
roslaunch 2D_Navigation_Stack move_base.launch
```

特定のパッケージのノードファイルを実行する

rosrun パッケージ名 ノードファイル名

ex)
```
rosrun 2D_Navigation_Stack Key_telop.cpp
```