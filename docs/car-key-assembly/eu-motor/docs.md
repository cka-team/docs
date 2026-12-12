# EU 谐波关节 ROS2 绝对位置控制开发手册

## 1. 目标与组成

本包面向 ROS2 Humble，通过 JSON 话题控制 EU 谐波关节到达 INI 文件中预设的绝对位置，不依赖图形界面。

程序分为两个节点：

- `eu_can_receiver`：常驻接收端。独占 CAN 设备，解析 JSON 命令，调用 EU SDK，并持续发布电机状态。
- `eu_can_sender`：一次性发送端。把命令行参数转换为 JSON，确认接收端存在后发布一条命令并退出。

数据流：

```text
eu_can_sender / 业务节点
        │  /eu_can/command (std_msgs/String, JSON)
        ▼
eu_can_receiver ── EU harmonic SDK ── SocketCAN ── 关节电机
        │
        └─ /eu_can/status (std_msgs/String, JSON)
```

同一 CAN 适配器只能由一个接收端实例管理。业务程序通常只需要发布命令话题并订阅状态话题。

## 2. 环境与构建

已验证环境：Ubuntu 22.04、ROS2 Humble、GCC 11、x86_64。依赖：

```bash
sudo apt install ros-humble-desktop ros-humble-ament-index-cpp \
  ros-humble-std-msgs nlohmann-json3-dev
```

首次为当前用户配置 CAN 接口权限：

```bash
cd /path/to/eu_can_ros2
sudo ./scripts/setup_can_permissions.sh can0
```

注销并重新登录，然后构建：

```bash
cd /path/to/eu_can_ros2
source /opt/ros/humble/setup.bash
colcon build --base-paths . --symlink-install \
  --cmake-args -DPython3_EXECUTABLE=/usr/bin/python3
source install/setup.bash
```

如果未激活 Conda，通常可以省略 `-DPython3_EXECUTABLE`。若构建时报 `No module named catkin_pkg`，说明 ROS2 错用了 Conda Python，保留该参数重新构建即可。

## 3. INI 配置

默认配置文件为：

```text
config/motor_positions.ini
```

关键配置：

```ini
[can]
device_type=11              ; 4=USB2CAN，11=EU Canable，42=ZCAN USBCANFD-100U
device_index=0
can_interface=can0          ; Canable 的 SocketCAN 接口，用于启动前安全检查
baudrate=1000               ; kbit/s
node_id=1
start_nmt=true
auto_enable_on_connect=true ; CAN 连接成功后自动使能并松开抱闸
reconnect_interval_ms=2000

[motion]
velocity=100000             ; pulse/s
acceleration=100000         ; pulse/s^2
deceleration=100000
position_tolerance=100      ; 到位判断允许误差，pulse
min_position=-180000        ; 软件侧命令下限
max_position=180000         ; 软件侧命令上限

[safety]
brake_on_emergency_stop=true
brake_on_shutdown=true
allow_disable_release_brake=true

[positions]
0=0
1=90000
2=180000
3=-90000
4=-180000
```

`[positions]` 左侧是 ROS 命令使用的位置编号，右侧是绝对位置脉冲数。编号也可以是名称，例如 `home=0`、`work=90000`。接收端仅在启动时读取配置，修改后需要重启节点。

生产设备应按实际机械行程收紧 `min_position` 和 `max_position`，并同时正确配置驱动器自身的软件限位。

## 4. 启动接收端

使用默认配置：

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch eu_can_ros2 eu_can.launch.py
```

使用外部配置文件：

```bash
ros2 launch eu_can_ros2 eu_can.launch.py \
  config_file:=/absolute/path/motor_positions.ini
```

也可以直接启动：

```bash
ros2 run eu_can_ros2 eu_can_receiver --ros-args \
  -p config_file:=/absolute/path/motor_positions.ini
```

也可以用包内脚本直接运行，无需手工 `source`：

```bash
./scripts/run_ros2_receiver.sh
./scripts/run_ros2_receiver.sh /absolute/path/motor_positions.ini
```

配置为 systemd 开机启动：

```bash
sudo ./scripts/install_ros2_receiver_service.sh
systemctl status eu-can-ros2.service
journalctl -u eu-can-ros2.service -f
```

卸载开机服务：

```bash
sudo ./scripts/install_ros2_receiver_service.sh --uninstall
```

## 5. 控制流程

推荐操作顺序：

1. 启动 `eu_can_receiver`，观察日志确认 CAN 连接和自动使能成功。
2. 订阅 `/eu_can/status`，确认 `communication_ok=true` 且 `enabled=true`。
3. 发送 `control` 和预设位置编号，或发送 `control_pulse` 和自定义绝对脉冲位置。
4. 观察 `position_reached=true` 或驱动状态字的到位位。
5. 异常时发送 `emergency_stop`。

命令行发送示例：

```bash
# 默认会自动使能；关闭自动使能、自动使能失败或急停恢复时可显式使能
ros2 run eu_can_ros2 eu_can_sender enable

# 到达 INI 中编号 1 对应的绝对位置
ros2 run eu_can_ros2 eu_can_sender control 1

# 到达编号 2
ros2 run eu_can_ros2 eu_can_sender control 2

# 不查询 INI 预设表，直接到达绝对脉冲位置 45000
ros2 run eu_can_ros2 eu_can_sender control_pulse 45000

# 急停：停止控制、失能并按配置抱闸
ros2 run eu_can_ros2 eu_can_sender emergency_stop

# 失能并松开抱闸（关节可能自由下落）
ros2 run eu_can_ros2 eu_can_sender disable_release_brake
```

直接使用 ROS2 话题也完全等价：

```bash
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"enable\"}'"

ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control\",\"position\":1}'"

ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control_pulse\",\"pulse\":45000}'"
```

查看状态：

```bash
ros2 topic echo /eu_can/status std_msgs/msg/String
```

## 6. JSON 协议

### 6.1 命令话题

- 话题：`/eu_can/command`
- 类型：`std_msgs/msg/String`
- QoS：Reliable，深度 10

控制 INI 预设绝对位置：

```json
{"command":"control","position":1,"request_id":"optional-id"}
```

控制自定义绝对脉冲位置：

```json
{"command":"control_pulse","pulse":45000,"request_id":"optional-id"}
```

使能：

```json
{"command":"enable"}
```

急停：

```json
{"command":"emergency_stop"}
```

失能并松闸：

```json
{"command":"disable_release_brake"}
```

`position` 可以是 JSON 整数或字符串，最终按字符串键查询 INI。例如 `0` 查找 `[positions]` 中的 `0=...`，`"1"` 查找 `1=...`。

`pulse` 必须是 JSON 整数，不查询 `[positions]`，并且必须位于 `min_position` 和 `max_position` 之间。字符串 `"45000"` 会被拒绝，以避免模糊的协议输入。

### 6.2 状态话题

- 话题：`/eu_can/status`
- 类型：`std_msgs/msg/String`
- QoS：Reliable，深度 10

命令处理结果使用 `type=event`：

```json
{
  "type": "event",
  "ok": true,
  "event": "control",
  "message": "已下发预设位置 2 = 180000",
  "request_id": "optional-id",
  "connected": true,
  "enabled": true,
  "emergency_latched": false,
  "node_id": 1,
  "stamp_ns": 123456789
}
```

自定义脉冲命令成功时，`event` 为 `control_pulse`，消息例如 `已下发自定义脉冲位置 45000`。

周期状态使用 `type=telemetry`：

```json
{
  "type": "telemetry",
  "connected": true,
  "communication_ok": true,
  "enabled": true,
  "emergency_latched": false,
  "actual_position": 179980,
  "target_source": "preset",
  "target_position_key": "2",
  "target_position": 180000,
  "position_reached": true,
  "target_reached_bit": true,
  "status_word": 1063,
  "error_code": 0,
  "brake_released": true,
  "node_id": 1,
  "stamp_ns": 123456789
}
```

`position_reached` 是接收端按 `abs(actual-target) <= position_tolerance` 计算的结果；`target_reached_bit` 来自 CiA 402 状态字 Bit 10。业务侧可同时检查两者，并确认 `error_code=0`。

`target_source=preset` 时 `target_position_key` 是 INI 编号；`target_source=custom_pulse` 时 `target_position_key=null`。无已下发目标时 `target_source=none` 且 `target_position=null`。

## 7. 业务节点接入示例

C++ 发布端只需发布 JSON 字符串：

```cpp
auto publisher = node->create_publisher<std_msgs::msg::String>(
    "/eu_can/command", rclcpp::QoS(10).reliable());

std_msgs::msg::String message;
message.data = R"({"command":"control","position":1,"request_id":"job-42"})";
publisher->publish(message);
```

业务程序应订阅 `/eu_can/status`，用 `request_id` 关联命令接受结果，再等待遥测中的 `position_reached=true`。收到 `ok=false`、`communication_ok=false` 或非零 `error_code` 时，不应继续发送运动命令。

## 8. 安全语义

- `enable`：启动 NMT，设置 PP 模式，依次发送控制字 `0x06 → 0x07 → 0x0F`，电机建立保持力矩后松闸。
- `auto_enable_on_connect`：默认为 `true`，首次连接或重连成功后自动执行上述 `enable` 流程。设为 `false` 可恢复为必须手动使能。
- `control`：只接受 INI 中存在且位于软件侧限位内的绝对位置；未使能或急停锁存时拒绝执行。
- `control_pulse`：直接接收自定义绝对脉冲整数，不查询 INI 预设表；超出 `min_position/max_position`、未使能或急停锁存时拒绝执行。
- `emergency_stop`：调用 SDK 停止控制，设置急停锁存，并默认抱闸。恢复必须显式发送 `enable`。
- `disable_release_brake`：先停止/失能，再主动松闸。该操作可能让垂直轴或受力关节自由下落；可将 `allow_disable_release_brake=false` 禁用。
- 进程正常退出：默认停止控制并抱闸，释放 SDK 后自动执行 `sudo -n ip link set <can_interface> down`。即使 SDK 初始化失败，退出时也会尝试关闭 Canable 接口。

软件急停不能替代符合安全等级要求的硬接线急停、驱动 STO、安全继电器和机械防坠装置。

## 9. 常见问题

### SDK 打开时要求管理员密码

执行包内权限配置脚本，然后注销重新登录：

```bash
sudo ./scripts/setup_can_permissions.sh can0
```

### 接收端一直显示 CAN 设备未连接

检查接口和权限：

```bash
ip -details link show type can
groups
sudo -n ip link set can0 down
```

同时确认 INI 的 `device_type`、`device_index` 和 `baudrate` 与适配器一致。
`device_type=11` 时还需确认 `can_interface` 对应的接口存在；接口暂时不存在时接收端不会退出，而会等待并自动重连。

### control 或 control_pulse 被拒绝

依次确认：已经发送 `enable`；`control` 的位置编号存在；`control_pulse` 的 `pulse` 是 JSON 整数；没有急停锁存；目标值位于 `min_position/max_position`；状态话题中 `connected=true`。

### 修改 INI 后没有生效

INI 只在接收端启动时读取，需要重启 `eu_can_receiver`。
