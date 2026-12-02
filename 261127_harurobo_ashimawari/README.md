# 足回り試走（関西春ロボコン2027 手動機）高レイヤー

DS4 → Khadas（ROS 2 Humble）→ USB2CAN → ESP32 ×2 で足回りを動かすための ROS 2 パッケージ。
仕様は [261127_足回り試走_仕様書.md](261127_足回り試走_仕様書.md) が正。

```
joy_node ─/joy─> teleop_node ─/cmd_vel─> omni_drive_node ─/wheel_cmd─> can_bridge_node ══CAN 0x100══> ESP32①②
```

| パッケージ | 役割 |
|---|---|
| `robot_teleop` | /joy → /cmd_vel |
| `omni_drive` | /cmd_vel → /wheel_cmd（逆運動学、50Hz） |
| `can_bridge` | /wheel_cmd → CAN ID 0x100（送信のみ） |
| `robot_bringup` | launch、`config/params.yaml`（値はすべてここ）、`scripts/can_up.sh` |

以下のコマンドは、とくに書いていなければ `ros2_ws` ディレクトリで実行する。

WSL2 で DS4 と USB2CAN を USB/IP 経由で使う場合は、[DualShock 4 / WSL2 起動手順](DualShock4_WSL2_ROS2_起動手順.md)を参照すること。WSL2 では `joy_linux_node` を使い、ノードを個別起動する。

## 1. 必要なパッケージのインストール（最初の1回）

ROS 2 Humble 本体は入っている前提。

```bash
sudo apt update
```

```bash
sudo apt install -y ros-humble-joy python3-can can-utils python3-colcon-common-extensions python3-pytest python3-yaml
```

## 2. ビルド

```bash
cd ros2_ws
```

```bash
source /opt/ros/humble/setup.bash
```

```bash
colcon build
```

```bash
source install/setup.bash
```

`params.yaml` や Python のコードを書き換えたら、`colcon build` と `source install/setup.bash` をやり直す。

## 3. 単体テスト

```bash
colcon test && colcon test-result --verbose
```

`Summary: 13 tests, 0 errors, 0 failures` と出れば OK。
- `omni_drive/test/test_kinematics_math.py`：仕様書 §5.3 の符号の表
- `can_bridge/test/test_can_protocol.py`：仕様書 §10.3 の例（`3D FD C3 02 3D FD C3 02`）

## 4. 実機で動かす

### 4.1 DS4 の軸・ボタン番号を確かめる（最初の1回）

`params.yaml` の軸・ボタン番号は仮の値。DS4 をつないで確かめる。

```bash
ros2 run joy joy_node
```

別のターミナルで（`source install/setup.bash` をしてから）：

```bash
ros2 topic echo /joy
```

スティックを動かし、ボタンを押して、`axes` と `buttons` の何番目が変わるかを見る。その番号を `src/robot_bringup/config/params.yaml` の `teleop_node` に書く（`axis_linear_x`、`axis_linear_y`、`axis_angular_z`、`button_slow`）。向きが逆の軸は `sign_...` を `-1.0` にする。

### 4.2 can0 を起動する

USB2CAN を挿してから、ワークスペース（`ros2_ws`）で実行する：

```bash
./src/robot_bringup/scripts/can_up.sh
```

インターフェース名とビットレートは `params.yaml` の `can_interface` と `can_bitrate` から読む。sudo のパスワードを聞かれる。

### 4.3 launch

```bash
ros2 launch robot_bringup teleop.launch.py
```

joy_node、teleop_node、omni_drive_node、can_bridge_node が起動する。R1 を押している間は速度が `slow_factor` 倍（0.3 倍）になる。

### 4.4 車輪の向きの確認（仕様書 §8-3）

車輪を浮かせて、前進・左平行移動・左旋回で各車輪の回る向きを見る。期待する向き（＋＝その車輪が機体を上から見て反時計回りに押す向き）：

| 指令 | FL | FR | RL | RR |
|---|---|---|---|---|
| 前進 | − | + | − | + |
| 左へ平行移動 | + | + | − | − |
| 左旋回（反時計） | + | + | + | + |

逆に回る車輪は、`params.yaml` の `wheel_signs`（並びは `[FL, FR, RL, RR]`）のその位置を `-1` にする。

## 5. ESP32 なしで確認する（vcan0、仕様書 §8-2）

vcan0 は PC の中だけで CAN を再現する仮想インターフェース。

### 5.1 vcan0 を作る

```bash
sudo modprobe vcan
```

```bash
sudo ip link add vcan0 type vcan && sudo ip link set vcan0 up
```

（`RTNETLINK answers: File exists` と出たら、もう作ってあるので次へ進む）

### 5.2 can_interface を vcan0 にして起動

`src/robot_bringup/config/params.yaml` を開き、`can_interface: can0` を `can_interface: vcan0` に書き換える。そのあと：

```bash
colcon build && source install/setup.bash
```

```bash
ros2 launch robot_bringup teleop.launch.py
```

ログに `vcan0 を開きました` と出ればよい。

### 5.3 candump で見る

別のターミナルで：

```bash
candump -td vcan0
```

- 何も触っていなくても `vcan0  100   [8]  00 00 00 00 00 00 00 00` が約 0.020 秒ごと（50Hz）に出る
- 左スティックを前に倒しきると（`scale_linear: 0.5`、`wheel_radius: 0.05` のとき）`3D FD C3 02 3D FD C3 02` になる
- 2 バイトずつ `[FL, FR, RL, RR]`、下位バイトが先。上位バイトが `FF`、`FE`、`FD` などなら負、`00`、`01`、`02` などなら正。§4.4 の表と符号が合うか確かめる

| 操作 | 例（仮の寸法のとき） | 符号 |
|---|---|---|
| 左スティック前 | `3D FD C3 02 3D FD C3 02` | − + − + |
| 左スティック左 | `C3 02 C3 02 3D FD 3D FD` | + + − − |
| 右スティック左 | `EE 02 EE 02 EE 02 EE 02` | + + + + |

DS4 が無くても、`/joy` を手で出して確かめられる（左スティック前に倒しきった状態）：

```bash
ros2 topic pub -r 20 /joy sensor_msgs/msg/Joy "{axes: [0.0, 1.0, 0.0, 0.0, 0.0, 0.0], buttons: [0,0,0,0,0,0,0,0,0,0,0,0,0]}"
```

確認が終わったら、`can_interface` を `can0` に戻して `colcon build` するのを忘れないこと。

### 5.4 vcan0 を消す

```bash
sudo ip link delete vcan0
```

## 6. 決まったら書き換える値（params.yaml）

- `wheel_radius`、`wheel_base_L`、`wheel_angles_deg`：今は仮の値。ハード班から値をもらう
- `teleop_node` の軸・ボタン番号：4.1 で確かめる
- `wheel_signs`：4.4 で確かめる

## 7. うまくいかないとき

- `can0 を開けません` が 5 秒ごとに出る：can0 がない。USB2CAN が挿さっているか、`ip link show can0` で確認して、`can_up.sh` を実行する。ノードは止めなくてよい（1 秒ごとに開き直している）
- `送信に失敗` が出る：CAN バスの相手がいない（ESP32 の電源が入っていない、配線、終端抵抗 120Ω）と、送信バッファがいっぱいになって出ることがある
- `/joy に指定の番号の軸・ボタンがありません`：params.yaml の番号が DS4 と合っていない（4.1）
- `ModuleNotFoundError: No module named 'can'`：`sudo apt install python3-can`
