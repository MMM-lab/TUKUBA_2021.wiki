# 第1回実証実験(2020 11/08)

- 出来た事
  - ROS, NUCLEO間でモータを動かす
  - 制御部分をPI制御ではなく, 目標値に比例ゲインを掛ける事で, PWMの値が振動しなくなる
  - 駐車場の地図を作成する
  - Navigation Stackの速度指令値を受けて移動(ただし精度は良くない)
- 出来ていない事または課題
  - モータのバッテリ消費量が多くパワーが足りない
    - より強力なバッテリと, エンコーダ付きDCモータ, モータードライバに切り替える？
    - http://t-frog.com/products/motor_driver/
  - rplidarの/scan情報をきちんとNavigation Stackに反映できていない
    - 現状/odomのみの情報を頼りに移動している
    - そもそも軸やtfがきちんとしているのであれば, turtlebot3で算出した指令値を使用してもいいのでは？
  - Navigation Stackを起動する事でrosserialの通信が不安定になる
    - wrong ~~ msg何たらというエラーはwait_msをもう少し上げれば改善しそう(前そうであった)
  - tfがおかしい
    - 静的tf https://ppdr.softether.net/ros-tf
    - 動的tf https://ppdr.softether.net/ros-tf2
    - tfを中心にrobotモデルを見直す
- 作業様子
![1](https://user-images.githubusercontent.com/52307432/98464817-b794d800-2208-11eb-80b2-329462b16e9f.png)
![3](https://user-images.githubusercontent.com/52307432/98464891-3a1d9780-2209-11eb-90af-b024223ffa6e.png)  

# 第1回実証実験(2020 12/30, 12/31)

- 出来た事
  - 二号機作成完了
  - ROS, NUCLEO間でモータを動かす
  - モーターを回して, ロータリーエンコーダの取得, PID制御のコード作成
  - rplidaerの/scanデータをNavihgaion Stackに反映
- 出来ていない事または課題
  - 新しいモータでrosserial通信
　- 制御ゲイン決め
- 作業様子
![1](https://user-images.githubusercontent.com/52307432/98464817-b794d800-2208-11eb-80b2-329462b16e9f.png)
![3](https://user-images.githubusercontent.com/52307432/98464891-3a1d9780-2209-11eb-90af-b024223ffa6e.png)

