# look_ahead_control

## 経路追従

`ros2 launch look_ahead_control look_ahead_following.launch.py` で起動する。実機の推進系を切り離した状態で入出力を確認する。

- 経路と動作モードは `/mav/mission`、`/mav/modes` から受け取る。
- 位置入力は `odom_source` に応じて `/gnss/solution` または `/gnss_odom` を使う。
- 指令は `/rc_pwm` と `/cmd_vel`、評価用の記録は `/auto_log` と `/control_params` に出力する。

### 改良時の確認箇所

[制御本体](look_ahead_control/look_ahead_following.py) の `ilos_cte` は横偏差に積分値と `Kcte` の積を加えた値。現在の方位指令の計算後に積分値を更新し、次周期に使う。比較試験では先読み距離、ゲイン、位置入力と経路を記録する。起動設定は [launch](launch/look_ahead_following.launch.py) を参照。
