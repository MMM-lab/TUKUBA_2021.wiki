###### tags:`software/ros`

# move_baseのゴール判定の緩和方法

move_baseでは，ゴール位置とのxy方向の距離(半径？)がxy_goal_tolerance以下かつ姿勢yaw<yaw_goal_toleranceのときにゴール判定される．パラメータはbase_local_planner_params.yaml内で指定しないと反映できない(.launchでparam name='yaw_goal_tolerance' value ='xxx' とかではだめ)

```xml
<name>/yaw_goal_tolerance (double, default: 0.05)
The tolerance in radians for the controller in yaw/rotation when achieving its goal
<name>/xy_goal_tolerance (double, default: 0.10)
The tolerance in meters for the controller in the x & y distance when achieving a goal
```

http://wiki.ros.org/move_base