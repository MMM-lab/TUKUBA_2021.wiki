# rplidarをPCに接続する

# rplidarのUSBデバイス接続の権限を与える
```
sudo chmod 666 /dev/ttyUSB0
```
## src下のlaunch内に移動してrplidar_map.launchを実行する
```
roslaunch rplidar_map.launch
```
以下の画像の様にrvizで点群がきちんと出ていればOK

## 次に点群情報を使用してgmappingを実行する
```
roslaunch gmapping.launch
```

この時地図が作成されていく様子を確認するためには, rvizの左下のaddボタンを押してBy topicのmapを追加する必要がある.  
結果としては以下の画像のように出てくる.

## 作成してい地図を保存する
```
rosrun map_server map_sarver -f test
```
testは自分の好きなファイル名．このコマンドを実行したディレクトリに保存される. 基本的にはsrc/maps下で実行する.  
実行する事で, mapのpngファイルとyamlファイルが自動で生成される.