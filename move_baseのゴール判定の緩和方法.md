###### tags:`software/ros`

# move_baseのゴール判定の緩和方法

move_baseでは，ゴール位置とのxy方向の距離がxy_goal_toleranceかつ姿勢がyaw_goal_toleranceのときにゴール判定される．

```xml
<name>/yaw_goal_tolerance (double, default: 0.05)
The tolerance in radians for the controller in yaw/rotation when achieving its goal
<name>/xy_goal_tolerance (double, default: 0.10)
The tolerance in meters for the controller in the x & y distance when achieving a goal
```
![navigation](http://wiki.ros.org/move_base?action=AttachFile&do=get&target=overview_tf.png)  

## 参考資料
http://wiki.ros.org/base_local_planner