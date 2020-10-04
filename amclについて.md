###### tags:`software/ros`

# amclについて

amclのパラメータのうち以下の2つが十分に小さくないと，実機では自己位置推定が不安定になる．ロボットのraspiには，update_min_d=0.1, update_min_a=0.1程度にすることで自己位置推定がうまくいくようになった．

```
~update_min_d (double, default: 0.2 meters)
Translational movement required before performing a filter update.
~update_min_a (double, default: π/6.0 radians)
Rotational movement required before performing a filter update.
```

## 参考資料
http://wiki.ros.org/amcl