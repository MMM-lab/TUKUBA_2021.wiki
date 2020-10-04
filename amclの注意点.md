###### tags:`software/ros`

# amclの注意点

amclのパラメータのうち以下の2つが十分に小さくないと，実機では自己位置推定が飛ぶ（特に回転）．ロボットのraspiには，update_min_d=0.1, update_min_a=0.1程度にすることで自己位置推定がうまくいくようになった．
~update_min_d (double, default: 0.2 meters)
Translational movement required before performing a filter update.
~update_min_a (double, default: π/6.0 radians)
Rotational movement required before performing a filter update.