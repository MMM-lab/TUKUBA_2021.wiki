###### tags:`software/ros`

# base_local_planner.hのプログラムの流れ
ナビゲーションで使用されるローカルプランナーのためのインターフェイスを提供します。ナビゲーションスタック用のプラグインとして書かれたすべてのローカルプランナーは、このインターフェイスに従わなければなりません。

**1** 
ロボットの現在位置、向き、および速度が与えられると、ベースに送信する速度コマンドを計算します。cmd_vel ロボットベースに渡す速度コマンドを記入します。有効なベロシティコマンドが見つかった場合は真、そうでない場合は偽

virtual bool computeVelocityCommands(geometry_msgs::Twist& cmd_vel) = 0;

**2** 
現地プランナーによるゴールポーズが達成されているかどうかの確認
達成された場合は真、そうでない場合は偽

virtual bool isGoalReached() = 0;

**3** 
地元のプランナーがフォローしているプランを設定する
計画 地元のプランナーに渡す計画
プランが正常に更新された場合は真、そうでない場合は偽

virtual bool setPlan(const std::vector<geometry_msgs::PoseStamped>& plan) = 0;

**4** 
ローカルプランナーを構築する
ローカルプランナーのこのインスタンスに与える名前
変換リスナーへのポインタ
現地の計画にコストを割り当てる際に使用するコストマップ
virtual void initialize(std::string name, tf2_ros::Buffer* tf, costmap_2d::Costmap2DROS* costmap_ros) = 0;

この4つの関数を実装しなくてはいけない.

流れを示す.

---
1 : コンストラクタ
2 : initialize
3 : setPlan
4 : computeVelocityCommands
5 : isGoalReached

上記の3 ~ 5を繰り返してGOALに向かう

---