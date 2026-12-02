# DualShock 4 から ESP32 までの起動手順（WSL2 / ROS 2 Humble）

DualShock 4 の入力を ROS 2 の `/joy` に配信し、`robot_teleop`、`omni_drive`、USB2CAN を経由して ESP32 のシリアルモニターで受信確認する手順です。

## 構成

```text
DualShock 4
  -> /dev/input/js0
  -> joy_linux_node
  -> /joy (sensor_msgs/msg/Joy)
  -> teleop_node
  -> /cmd_vel (geometry_msgs/msg/Twist)
  -> omni_drive_node
  -> /wheel_cmd (std_msgs/msg/Float32MultiArray)
  -> can_bridge_node
  -> can0 (SocketCAN, 1 Mbps)
  -> USB2CAN
  -> ESP32
```

## 1. Windows から USB 機器を WSL に渡す

Windows PowerShell で、接続中の USB 機器と BUSID を確認します。

```powershell
usbipd list
```

DualShock 4（`054c:09cc`）と USB2CAN（今回の機器は `1d50:606f canable2 gs_usb`）を、それぞれ表示された現在の BUSID で WSL に attach します。

```powershell
usbipd attach --wsl --busid <DS4のBUSID>
usbipd attach --wsl --busid <USB2CANのBUSID>
```

状態が `Shared` でない機器は、管理者 PowerShell で一度 bind してから attach します。

```powershell
usbipd bind --busid <対象機器のBUSID>
```

BUSID は接続ごとに変わる場合があります。過去の番号を決め打ちせず、毎回 `usbipd list` で確認してください。ESP32 のシリアルモニター用 CH340（例：`USB-SERIAL CH340 (COM6)`）はWindows側で使うため、USB2CANと間違えてWSLにattachしないでください。

## 2. WSL で USB と CAN インターフェースを確認する

```bash
lsusb
ls -l /dev/input/js0
ip -details link show can0
```

`lsusb` に DS4 と USB2CAN が表示され、`/dev/input/js0` が存在することを確認します。`can0` が存在し、まだ `DOWN` の場合は、設定ファイルに合わせて 1 Mbps で起動します。

```bash
sudo ip link set can0 up type can bitrate 1000000
ip -details link show can0
```

`state UP`、`can state ERROR-ACTIVE`、`bitrate 1000000` が表示されればCANインターフェースは起動しています。`ERROR-ACTIVE` は通常のCAN動作状態です。`can0` が存在しない場合はROSノードを起動せず、USB2CANのattachとLinux側の認識を先に確認してください。

## 3. ROS 2 ノードを起動する

以下の例では、ワークスペースが `~/robocon_study/261127_harurobo_ashimawari/ros2_ws` にあるものとします。以降は各ノードを別々のWSLターミナルで起動します。**各ターミナルで**ROS環境をsourceしてください。

```bash
source /opt/ros/humble/setup.bash
source ~/robocon_study/261127_harurobo_ashimawari/ros2_ws/install/setup.bash
```

### ターミナル1：DualShock 4 の `/joy` 配信

```bash
ros2 run joy_linux joy_linux_node --ros-args \
  -p dev:=/dev/input/js0 \
  -p deadzone:=0.05 \
  -p autorepeat_rate:=20.0
```

### ターミナル2：`/joy` の入力確認

```bash
ros2 topic info /joy
ros2 topic hz /joy
ros2 topic echo /joy
```

`/joy` の型が `sensor_msgs/msg/Joy` であること、周期が約20 Hzであること、スティック操作で `axes`、ボタン操作で `buttons` の値が変化することを確認します。`joy_linux_node` がすでに起動している場合は、2つ目を起動しないでください。

### ターミナル3：`/joy` から `/cmd_vel` へ変換

```bash
ros2 run robot_teleop teleop_node --ros-args --params-file \
  ~/robocon_study/261127_harurobo_ashimawari/ros2_ws/src/robot_bringup/config/params.yaml
```

別のターミナルで以下を実行し、スティック操作で値が変化することを確認できます。

```bash
ros2 topic echo /cmd_vel
```

### ターミナル4：`/cmd_vel` から車輪指令へ変換

```bash
ros2 run omni_drive omni_drive_node --ros-args --params-file \
  ~/robocon_study/261127_harurobo_ashimawari/ros2_ws/src/robot_bringup/config/params.yaml
```

別のターミナルで `/wheel_cmd` を確認します。4つの値がスティック操作に応じて変化することを確認してください。

```bash
ros2 topic echo /wheel_cmd
```

### ターミナル5：CAN 送信

ESP32 の PlatformIO シリアルモニターを **115200 baud** で開き、テスト用スケッチの `CAN Started` を確認してから起動します。

```bash
ros2 run can_bridge can_bridge_node --ros-args --params-file \
  ~/robocon_study/261127_harurobo_ashimawari/ros2_ws/src/robot_bringup/config/params.yaml
```

ESP32 側に `ID=0x100 DLC=8` と `FL/FR/RL/RR` が表示され、スティック操作に応じて値が変わればCAN受信まで確認できています。CANデータは4つの `int16` 値をリトルエンディアンで並べたものです。`cmd_scale` は100なので、表示値 `100` は `1.00 rad/s` に相当します。

## 軸・ボタン設定

`src/robot_bringup/config/params.yaml` の `teleop_node` 設定は仮値です。現在の `/joy` メッセージを見て実際の番号と一致することを確認してください。

- `axis_linear_x`: 左スティック上下
- `axis_linear_y`: 左スティック左右
- `axis_angular_z`: 右スティック左右
- `button_slow`: R1（押している間は低速）
- `scale_linear`、`scale_angular`: 最大指令値

スティック操作で `/joy` は変わるのに `/cmd_vel` が変わらない場合は、この軸・ボタン番号や符号を見直します。

## 停止と注意事項

停止するときは、まず `can_bridge_node` を `Ctrl+C` で停止し、その後 `omni_drive_node`、`teleop_node`、`joy_linux_node` を停止します。

- `can_bridge_node` は `/wheel_cmd` を実CANへ送信します。初回確認時は車輪を浮かせ、非常停止できる状態にしてください。
- ESP32 の受信表示用スケッチはCANフレームを表示するテスト用です。モーター制御を行うファームウェアを使う場合は、特に慎重に確認してください。
- CAN設定済みの環境では `can_up.sh` を実行せず、既存のCANインターフェース設定を不用意にdown/upしないでください。
- `robot_bringup teleop.launch.py` は標準 `joy_node` と `can_bridge_node` も起動します。この手順では使用せず、上記ノードを個別に起動してください。
- WSL再起動後やUSB再接続後はUSBを再attachし、`can0` が `DOWN` なら 1 Mbps で起動し直してください。
