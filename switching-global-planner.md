###### tags:`software/ros`

# switching global planner

## switching global planner?
https://answers.ros.org/question/9888/switching-global-planner/

## How to switch the planner of move_base during the navigation?
https://answers.ros.org/question/265958/how-to-switch-the-planner-of-move_base-during-the-navigation/
上記質問の続きでglobal_pathの動的変更は出来た模様
以下が解答内容

### Answer
リンクした質問で述べたように、move_baseソースをいじる代わりに、move_baseからゴールを取得して条件付きで目的のプランナーに渡すプランナーを作成できます。
move_base側には、親プランナーであるアクティブなプランナーが1つあります。それは決して変わることはありません。ただし、プランナーでは、使用する可能性のあるすべてのプランナーを初期化し、move_baseから取得した目標を目的のプランナーに渡します。動的再構成でアクティブプランナーを変更することもできます。

move_baseソースでは何も変更しません。**新しいグローバルプランナープラグインを作成し、このプランナーをグローバルプランナーとして使用するだけです。**では initialize、あなたの新しいプラグインの方法、で、その後（navfnまたはglobal_plannerのような）あなたが望む他のグローバルプラグインを初期化するmakePlanだけ渡し、あなたの新しいプラグインの方法start、goalおよびplan直接のパラメータmakePlanしたいプランナーの方法。そしてもちろん、それに応じてメソッドを返します。

### 新しいグローバルプランナープラグインの作成方法(ROS.orgのTutorials)

http://wiki.ros.org/navigation/Tutorials/Writing%20A%20Global%20Path%20Planner%20As%20Plugin%20in%20ROS

以下に作成手順を示す

### パスプランナークラスの作成
**1** パスプランナークラス( global_planner.h)の作成

**2** クラスの実装
考慮すべき重要な点がいくつかあります。

**・** PlannerをBaseGlobalPlannerプラグインとして登録します。これは、PLUGINLIB_EXPORT_CLASS（global_planner :: GlobalPlanner、nav_core :: BaseGlobalPlanner）命令によって行われます。これには、ライブラリ#include <pluginlib / class_list_macros.h>を含める必要があります。

**・** makePlan（）メソッドの実装：開始パラメーターと目標パラメーターは、それぞれ初期位置とターゲット位置を取得するために使用されます。この例示的な実装では、計画ベクトルは開始位置（plan.push_back（start））で開始されます。次に、20の新しいダミーの場所がforループの計画に静的に挿入され、次に目標の場所が最後の場所として計画に挿入されます。次に、この計画されたパスはmove_baseグローバルプランナーモジュールに送信され、ROSトピックnav_msgs / Pathを介してパブリッシュされ、ローカルプランナーモジュールによって受信されます。**

グローバルプランナークラスが完成したので、2番目のステップである、グローバルプランナーがmove_baseパッケージのグローバルプランナーモジュールnav_core :: BaseGlobalPlannerに統合するための**プラグイン**を作成します。

**3** コンパイル
上記で作成したグローバルプランナーライブラリをコンパイルするには、CMakeLists.txtに追加する必要があります。これは追加されるコードです：

add_library(global_planner_lib src/path_planner/global_planner/global_planner.cpp)

次に、ターミナルでcatkinワークスペースディレクトリでcatkin_makeを実行して、バイナリファイルを生成します。これにより、libディレクトリ〜/ catkin_ws / devel / lib / libglobal_planner_libにライブラリファイルが作成されます。CMakeLists.txtで宣言されたライブラリ名global_planner_libに「lib」が追加されていることを確認します

### プラグインを書く

新しいプラグインを作成するために必要なすべての手順に従うことが重要です。5つのステップがあります。

**1** プラグイン登録
まず、グローバルプランナークラスをエクスポートしてプラグインとして登録する必要があります。クラスを動的にロードできるようにするには、クラスをエクスポートされたクラスとしてマークする必要があります。

**2** プラグイン記述ファイル
2番目のステップは、記述ファイルにプラグインを記述することです。プラグイン記述ファイルは、プラグインに関するすべての重要な情報を機械読み取り可能な形式で格納するXMLファイルです。これには、プラグインが含まれているライブラリ、プラグインの名前、プラグインのタイプなどに関する情報が含まれています。

**3** ROSパッケージシステムへのプラグインの登録
exportタグブロック内のpackage.xmlにあるプラグイン記述ファイルを指す必要があります。

${prefix}自動的にファイルへの完全なパスを決定します

上記のエクスポートコマンドが適切に機能するためには、提供するパッケージがプラグインインターフェイスを含むパッケージ（グローバルプランナーの場合はnav_core）に直接依存している必要があります

**4** 利用可能なプラグインについてROSパッケージシステムをクエリする

rospack plugins --attrib=plugin nav_core

私たちのプラグインは、パッケージの下で利用可能になりましたことを確認しglobal_planner、ファイルに指定されている/home/akoubaa/catkin_ws/src/global_planner/global_planner_plugin.xmlあなたはまた、他のプラグインがすでに存在観察することができます

**これで、プラグインが使用できるようになりました。**