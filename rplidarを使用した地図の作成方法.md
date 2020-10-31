# rplidarをPCに接続する
![S__13295618](https://user-images.githubusercontent.com/52307432/97778398-3ca14100-1bba-11eb-8ee8-62815baebb2a.jpg)
# rplidarのUSBデバイス接続の権限を与える
```
sudo chmod 666 /dev/ttyUSB0
```
# src下のlaunch内に移動してrplidar_map.launchを実行する 
https://github.com/MMM-lab/TUKUBA_2021/blob/2D-Navigation_Stack/workspace/src/launch/rplidar_map.launch

```
roslaunch rplidar_map.launch
```
以下の画像の様にrvizで点群がきちんと出ていればOK

![Screenshot from 2020-10-31 04-14-39](https://user-images.githubusercontent.com/52307432/97778175-c2bc8800-1bb8-11eb-8cf2-536d49f0db21.png)

# 次に点群情報を使用してgmappingを実行する
https://github.com/MMM-lab/TUKUBA_2021/blob/2D-Navigation_Stack/workspace/src/launch/gmapping.launch

```
roslaunch gmapping.launch
```

この時地図が作成されていく様子を確認するためには, rvizの左下のaddボタンを押してBy topicのmapを追加する必要がある.  
結果としては以下の画像のように出てくる.

![Screenshot from 2020-10-31 04-31-44](https://user-images.githubusercontent.com/52307432/97778182-d23bd100-1bb8-11eb-980d-934c36044033.png)

# 作成してい地図を保存する
```
rosrun map_server map_sarver -f test
```
testは自分の好きなファイル名．このコマンドを実行したディレクトリに保存される. 基本的にはsrc/maps下で実行する.  
実行する事で, mapのpngファイルとyamlファイルが自動で生成される.

![Screenshot from 2020-10-31 04-37-38](https://user-images.githubusercontent.com/52307432/97778198-f4cdea00-1bb8-11eb-9940-88f7912bc837.png)

# 作成した地図の結果
以下のサイトで今回作成したpgmファイルをpngに変換した結果.  
https://convertio.co/ja/pgm-png/

![test](https://user-images.githubusercontent.com/52307432/97778259-745bb900-1bb9-11eb-80b5-81730dee231f.png)


きちんと地図が作成されている事が確認できる.