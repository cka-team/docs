# ROS 资源接口

本页说明资源节点提供的 ROS 2 Service、Action 和 Topic。设备的安装、配置和启动见[项目介绍](../index.md)；通过 HTTP 调用相同接口见 [FastAPI 接口](fastapi.md)。

以下用 `<arm>` 表示 `/arm_l/l` 或 `/arm_r/r`，实际接口取决于启动配置。示例需在已加载 ROS 和工作空间环境的终端中运行；可用 `ros2 service list`、`ros2 action list` 和 `ros2 topic list` 查看当前存在的接口。

## 机械臂

| 接口 | 类型 | 用途 |
| --- | --- | --- |
| `<arm>/execute` | `assembly_interfaces/srv/Execute` | 同步执行运动、配置和末端命令 |
| `<arm>/eef/execute` | `assembly_interfaces/srv/Execute` | 独立执行末端命令，可与机械臂运动并发 |
| `<arm>/stop` | `assembly_interfaces/srv/Execute` | 独立处理停止和软件急停 |
| `<arm>/get_state` | `assembly_interfaces/srv/State` | 按类型查询机械臂或末端状态 |
| `<arm>/execute_action` | `assembly_interfaces/action/Execute` | 执行可取消的力控任务 |
| `<arm>/observation` | `assembly_interfaces/msg/Observation` | 持续发布机械臂观测 |

### 调用格式

`Execute` 服务请求包括 `command`、`param_keys` 和 `param_values`。后两项是长度和顺序对应的字符串数组，数字和数组也要写成字符串，例如 `param_values: ['100', '[0,0,0]']`。缺省参数可省略，代码按键值对逐项配对；长度不一致会丢弃多余项。响应包含 `success`、`message`、`error_code` 和字符串数组 `result_keys`、`result_values`，应检查 `success`。

```bash
# 查询状态，不会使机械臂运动
ros2 service call /arm_l/l/get_state assembly_interfaces/srv/State \
  "{type: 'robot_status'}"

# 设置参数的调用格式：修改 Rokae 在线速度倍率
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'set_adjust_speed_online', param_keys: ['speed_ratio'], param_values: ['0.2']}"
```

### 同步命令

下表列出 `<arm>/execute` 的 `command` 和 `param_keys`。未标明默认值的参数为必填。关节角为弧度；位姿 `pose`/`aux` 为 `[x,y,z,rx,ry,rz]`，前三项单位米、后三项弧度。数组通过字符串传入，如 `'[0.1,0.2,0.3,0,0,0]'`。

`eef_open`、`eef_close`、`gripper_move`、`hand_move` 和 `suction_jog` 也可以用 `<arm>/eef/execute` 调用，参数和返回值相同；原接口继续可用。两个入口的末端命令会依次执行。末端状态仍通过 `<arm>/get_state` 查询。实际并发能力还取决于设备和厂商 SDK。

```bash
ros2 service call /arm_l/l/eef/execute assembly_interfaces/srv/Execute \
  "{command: 'eef_open'}"
```

| 命令 | 参数及作用 | 支持情况 |
| --- | --- | --- |
| `enable`、`disable` | 无参数；上电使能、下使能 | Rokae、Realman |
| `collision_recovery` | 无参数；恢复控制器状态，Realman 软件急停后也使用此命令恢复 | Rokae、Realman |
| `move_absj` | `joints`：每点为实际轴数的关节角；可传多点，例如 `'[j1,...], [j1,...]'` | Rokae、Realman |
| `move_absj_offset` | `joints`：按实际轴数传一组关节增量（弧度），六轴臂也可在第 7 位补 0。读取当前位置后计算目标，非原子操作 | 六轴、七轴机械臂 |
| `move_j` | `pose`：关节插补到笛卡尔位姿；可按 `move_absj` 格式传多点 | Rokae、Realman |
| `move_l` | `pose`：一个直线运动终点 | Rokae、Realman |
| `move_c` | `pose`：终点；`aux`：圆弧中间点 | Rokae、Realman |
| `move_l_offset_xyz` | `offset`：`[dx,dy,dz]`，单位米；旧别名 `move_offset` | Rokae、Realman |
| `move_l_offset_pose` | `offset`：`[dx,dy,dz,drx,dry,drz]`，位置单位米、姿态增量单位**度**；旧别名 `move_offset_2` | Rokae、Realman |
| `move_cf` | `pose`：终点；`aux`：中间点；`angle` 默认 `2` rad；`speed` 默认 `100`；`zone` 默认 `10` | Rokae |
| `move_sp` | `pose`：终点；`r0=0.1` m；`rstep=0.05` m/rad；`angle=1` rad；`dir=1` 顺时针、`0` 逆时针；`speed=100` | Rokae |

上述运动命令除 `move_sp` 外均可传 `speed` 和 `zone`。不传时，各适配器的默认值如下，`move_l_offset_pose` 使用节点的固定默认值：

| 命令 | Rokae `speed` / `zone` | Realman `speed` / `zone` |
| --- | --- | --- |
| `move_absj`、`move_absj_offset` | `500` / `10` | `50` / `0` |
| `move_j` | `200` / `10` | `50` / `0` |
| `move_l`、`move_c`、`move_l_offset_xyz` | `100` / `10` | `50` / `0` |
| `move_l_offset_pose` | `100` / `10` | `100` / `10` |

Rokae 的 `speed` 和 `zone` 传给厂商 SDK，笛卡尔运动速度单位通常为 mm/s。Realman 将输入 `speed` 的 `0..1000` 映射为 SDK 的 `1..100%`，`zone` 必须是 `0..100` 的整数百分比；两个品牌的数值不等价。

#### 运动命令示例

以下示例会实际控制机械臂。点位、速度和路径仅用于展示参数格式，执行前需完成使能，并按实际工作空间、当前位姿和设备型号调整，确认整条路径可达。

七轴机械臂按顺序经过两个关节点，`joints` 的多个点放在同一个字符串内；六轴机械臂每点应改为 6 个值：

```bash
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'move_absj', \
    param_keys: ['joints', 'speed', 'zone'], \
    param_values: ['[0,0,0,0,0,0,0], [0.1,0,0,0,0,0,0]', '100', '0']}"
```

圆弧运动中，`aux` 是中间点，`pose` 是终点；两者都按 `[x,y,z,rx,ry,rz]` 填写。当前点、中间点和终点须能确定一条有效圆弧：

```bash
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'move_c', \
    param_keys: ['pose', 'aux', 'speed', 'zone'], \
    param_values: ['[0.40,0.10,0.30,3.14,0,0]', \
                   '[0.45,0.05,0.30,3.14,0,0]', '50', '0']}"
```

位姿增量的前三项是位置增量（米），后三项是姿态增量（度）。下面让 Z 增加 0.01 m、`rz` 增加 5°；姿态增量按欧拉角分量相加：

```bash
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'move_l_offset_pose', \
    param_keys: ['offset', 'speed', 'zone'], \
    param_values: ['[0,0,0.01,0,0,5]', '50', '0']}"
```

Rokae 螺旋运动示例：终点 `pose` 后依次传入初始半径 `r0`、每弧度半径变化量 `rstep`、旋转角 `angle`、方向 `dir` 和速度 `speed`：

```bash
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'move_sp', \
    param_keys: ['pose', 'r0', 'rstep', 'angle', 'dir', 'speed'], \
    param_values: ['[0.40,0.10,0.30,3.14,0,0]', '0.01', '0.005', '1', '1', '50']}"
```

其他配置与末端命令：

| 命令 | 参数及作用 | 支持情况 |
| --- | --- | --- |
| `set_default_zone` | `zone=10`，范围 `0..200` | Rokae |
| `set_default_speed` | `speed=100`，范围 `0..4000`，单位 mm/s | Rokae |
| `set_adjust_speed_online` | `speed_ratio=0.3`，范围 `0.01..1` | Rokae |
| `enable_drag` | `space` 默认 `0`：关节空间，`1`：笛卡尔空间；`type` 默认 `2`：自由，`0` 平移、`1` 旋转；关节空间只支持自由 | Rokae |
| `disable_drag` | 无参数 | Rokae |
| `set_toolset` | `tool_name=tool0`，`wobj_name=wobj0`；Realman 使用控制器中已存在的名称 | Rokae、Realman |
| `set_custome_toolset` | `ref`、`end` 必填，各为 6 项位姿（米/弧度）；`tool_name=tool_1`；`load_mass` 可选，单位 kg。命令拼写为 `custome` | Rokae |
| `set_eef_toolset`、`set_base_toolset` | 无参数；设置末端或基座工具坐标系 | Rokae |
| `calibrate_force_sensor` | 无参数；力传感器标定 | Rokae |
| `eef_open`、`eef_close` | 无参数；夹爪张开/闭合、灵巧手执行配置的手势，或吸盘开始吸气/关闭 | 已配置且支持相应操作的末端 |
| `set_gripper_speed` | `speed` 必填，整数 `1..100`，设置当前节点运行期间的默认夹爪速度 | ZX、IR EG2、DH PGEA |
| `hand_move` | `pose`（手势名）或 `position`（位置列表）二选一，可选 `speed`；等待到位 | ROHand |
| `gripper_move` | `trq=20`（`20..100`）、`position=0`（`0..1000`）、`speed=10`（`1..100`）；等待到位 | DH PGEA、ZX 夹爪 |
| `suction_jog` | 无参数；吸盘点动 | `suction`、`portable_suction` |

吸盘的 `eef_close` 对 `suction` 是暂停吸气，对 `portable_suction` 是打开放气阀。

#### 工具坐标系和夹爪示例

设置 Rokae 自定义工具坐标系：`ref` 为参考坐标系位姿，`end` 为末端坐标系位姿，`load_mass` 为负载质量。下例的末端 Z 偏移为 0.12 m、负载为 0.5 kg；使用时应替换为实际标定值，`tool_name` 不会持久化到控制器。

```bash
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'set_custome_toolset', \
    param_keys: ['tool_name', 'ref', 'end', 'load_mass'], \
    param_values: ['tool_1', '[0,0,0,0,0,0]', '[0,0,0.12,0,0,0]', '0.5']}"
```

Realman 使用 ZX 两指夹爪时，在示教器启用 RM_ARM+ 并确认设备在线，在 `.config/assembly_resources.yaml` 对应机械臂下设置 `end_effector: zx`。位置 `0` 对应设备下限（闭合），`1000` 对应上限（张开）。高级控制要求固件支持 SDK 的 `rm_set_hand_force` 和 `rm_set_hand_speed`，力度和速度按百分比传入。

ZX 的 `eef_close` 在到达闭合端或闭合移动后稳定停止时返回成功。中途停止时响应会给出停住的位置，实际抓取结果需现场确认。

调用 `set_gripper_speed` 后，三种夹爪的 `eef_open`、`eef_close` 都使用该速度。ZX 和 DH PGEA 的 `gripper_move` 省略 `speed` 时也使用该速度。显式传给 `gripper_move` 的速度仅用于当次。默认值保存在当前资源节点内，重启后如需指定默认速度，请重新调用。

```bash
ros2 service call /arm_l/l/eef/execute assembly_interfaces/srv/Execute \
  "{command: 'set_gripper_speed', param_keys: ['speed'], param_values: ['40']}"
```

让 DH PGEA 或 ZX 夹爪以力度 `30`、速度 `50` 移动到位置 `500`：

```bash
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'gripper_move', \
    param_keys: ['trq', 'position', 'speed'], \
    param_values: ['30', '500', '50']}"
```

##### OYHand 灵巧手

关闭 RM_ARM+，将工具 RS485 设为 Modbus RTU 主站（115200）。在 `.config/assembly_resources.yaml` 对应机械臂下设置 `end_effector: rohand`，在文件顶层配置手势，保存后重启资源节点。

```yaml
end_effector:
  rohand:
    device: 2
    eef_open: fist_open
    eef_close: fist_close
    pose:
      pinch: [12000, 18000, 0, 0, 0, 60000]
```

`eef_open` 和 `eef_close` 可填手势名或位置列表。`pose` 中的同名手势覆盖内置预设。

`hand_move` 用 `pose` 调用手势，或用 `position` 直接指定位置。以下示例分别使用统一速度和逐轴速度。

```bash
ros2 service call /arm_l/l/eef/execute assembly_interfaces/srv/Execute \
  "{command: 'hand_move', param_keys: ['pose', 'speed'], param_values: ['pinch', '20']}"

ros2 service call /arm_l/l/eef/execute assembly_interfaces/srv/Execute \
  "{command: 'hand_move', param_keys: ['position', 'speed'], param_values: ['[12000,18000,0,0,0]', '[15,20,25,25,25]']}"
```

- `position` 依次为拇指弯曲、食指、中指、无名指、小指、拇指旋转（`0..65535`）。前五项缺项补零，省略第六项保持当前角度。改变拇指旋转角度前会先展开五指。
- `speed` 为整数百分比（`0..100`），可填单值或按上述顺序填 5 个弯曲速度、6 个含旋转的速度。速度为 `0` 的轴须全程保持原位。省略时沿用设备速度。

### 停止

`stop` 和 `soft_emergency_stop` 必须调用 `<arm>/stop`，不能通过 `<arm>/execute` 调用；省略 `command` 等同于 `stop`。

```bash
ros2 service call /arm_l/l/stop assembly_interfaces/srv/Execute \
  "{command: 'stop'}"
```

`stop` 停止普通运动；Rokae 的此命令不处理力控，力控应取消对应 Action。`soft_emergency_stop` 触发软件急停：Realman 恢复使用 `collision_recovery`，Rokae 恢复使用 `enable`。Rokae 的急停服务返回表示已触发，后台下电和清理可能尚未完成。软件急停不能代替硬件急停。

### 状态查询

`<arm>/get_state` 的请求为 `type` 字符串，响应为 `success`、`message`、`state_keys`、`state_values`；值均为字符串，按顺序与键对应。

| `type` | 返回键或内容 | 说明 |
| --- | --- | --- |
| `joints` | `j1` … `j7` | 实际返回数量依轴数而定，单位 rad |
| `cartesian` | `x,y,z,rx,ry,rz` | 位置 m，姿态 rad |
| `wrench` | `fx,fy,fz,mx,my,mz` | 力 N、力矩 Nm；Rokae |
| `robot_status` | `operation_state,operate_mode,power_state` | 控制器状态 |
| `get_toolset` | `toolset_data` | 工具坐标系数据 |
| `get_eef_type` | `eef_type` | 已配置的末端类型 |
| `get_eef_status`、`get_eef_position` | `eef_status`、`eef_position` | 末端状态/位置，格式依设备而定 |
| `get_gripper_status`、`get_gripper_position` | `gripper_status`、`gripper_position` | 夹爪状态/当前位置，需末端支持 |

`state_values` 中的复杂值可能是 Python 字典的字符串表示，不一定是 JSON；查询失败时检查 `message`。

### Action：力控

`<arm>/execute_action` 使用 `assembly_interfaces/action/Execute`。Goal 与同步 `Execute` 请求相同；Result 包含 `success`、`message`、`result_keys`、`result_values`、`error_code`；Feedback 包含 `status`、`progress`、`feedback_keys`、`feedback_values`。当前注册的三个力控命令仅 Rokae 实现，Realman 不支持。

力控前应完成机械臂使能、工具坐标系和负载配置，并在机械臂静止时校准力传感器：

```bash
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'calibrate_force_sensor'}"
```

```bash
# 示例数值需按设备、工具和现场任务调整；执行会启动力控
ros2 action send_goal --feedback /arm_l/l/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_cartesian_control', param_keys: ['stiffness', 'desired_force', 'run_timeout'], param_values: ['[1000,1000,500,500,500,500]', '[0,0,5,0,0,0]', '10']}"
```

三个命令都支持 `toolset`（`tool0` 或 `tool_eef`，默认 `tool_eef`）和 `run_timeout`（秒，默认 `60`）。持续模式下，到时停止并返回 `error_code=-3`；设为 `0` 则持续到取消或停止。取消请求被接受不代表设备已停稳，需继续确认 Action 结果和设备状态。`tool_eef` 需要在该臂的配置中正确设置工具参数。

使用 ROS 2 Humble 的 `ros2 action send_goal` 时，Goal 接受后可在该终端按 `Ctrl+C` 发送取消请求；继续等待结果并确认设备状态。发送端退出或网络中断不等于设备已停止。

#### `fc_cartesian_control`

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `stiffness` | 必填 | 6 项笛卡尔刚度 |
| `desired_force` | 必填 | 6 项 `[Fx,Fy,Fz,Mx,My,Mz]`，单位 N/Nm |
| `control_type` | `1` | `0` 关节阻抗，`1` 笛卡尔阻抗 |
| `frame_type` | 随工具选择 | `tool0` 必须使用 `base`；`tool_eef` 必须使用 `tool` |
| `enable_condition` | `0` | `1` 开启力终止条件；`0` 为持续模式 |
| `force_range` | 条件模式必填 | `[Xmin,Xmax,Ymin,Ymax,Zmin,Zmax]`，单位 N |
| `is_inside` | `1` | `1` 超出范围时停止等待；`0` 进入范围时停止等待 |
| `condition_timeout` | `20` | 条件等待超时，范围 `1..600` 秒 |

条件模式使用 `condition_timeout`，不使用 `run_timeout`；条件满足或等待到时都可能正常结束，不能仅凭 `success` 判断是否触及力阈值。

以下是条件模式示例：使用 `tool_eef` 的工具坐标系，期望 Z 方向力为 4 N；X、Y、Z 任一方向的力超出 `force_range` 时停止等待，最长等待 20 秒。数值仅用于说明格式，需根据工具、接触方向和任务调整。

```bash
ros2 action send_goal --feedback /arm_l/l/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_cartesian_control', \
    param_keys: ['toolset', 'frame_type', 'control_type', 'stiffness', 'desired_force', \
                 'enable_condition', 'force_range', 'is_inside', 'condition_timeout'], \
    param_values: ['tool_eef', 'tool', '1', '[1000,1000,500,500,500,500]', '[0,0,4,0,0,0]', \
                   '1', '[-20,20,-20,20,-8,8]', '1', '20']}"
```

#### `fc_overlay_search`

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `mode` | `sine` | `sine` 正弦或 `lissajous` 莉萨如搜索 |
| `line_dir` | `1` | 正弦方向：`0` X、`1` Y、`2` Z |
| `amplitude`、`frequency`、`phase`、`bias` | `1.0`、`1.0`、`1.5708`、`1.0` | 正弦幅值、频率 Hz、相位 rad、偏置 |
| `plane` | `1` | 莉萨如平面：`0` XY、`1` XZ、`2` YZ |
| `amplitude_one`、`frequency_one` | `2`、`1` | 第一方向幅值、频率 Hz |
| `amplitude_two`、`frequency_two`、`phase_diff` | `4`、`2`、`0` | 第二方向幅值、频率 Hz、相位差 rad |
| `joint_max_vel` | `[3,3,3,3,3,3,3]` | 7 项非负的关节最大速度 |
| `joint_max_momentum` | `[0.1,0.1,0.1,0.055,0.055,0.055,0.055]` | 7 项非负的关节最大动量 |
| `joint_max_energy` | `[250,250,250,150,150,150,100]` | 7 项非负的关节最大能量 |
| `cartesian_max_vel` | `[1,1,1,2.5,2.5,2.5]` | 6 项非负的笛卡尔最大速度 |
| `move_offset` | 不传则不叠加位移 | 可选位移；格式和其他位移参数见下表 |

幅值、频率、偏置须非负；`phase` 和 `phase_diff` 的范围为 `0..π`。搜索位移执行完成后，搜索仍持续运行，直到取消或超时。

正弦搜索示例：沿 Z 方向搜索，频率 1 Hz、相位约为 π/2，持续模式的运行时限为 10 秒：

```bash
ros2 action send_goal --feedback /arm_l/l/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_overlay_search', \
    param_keys: ['mode', 'toolset', 'line_dir', 'amplitude', 'frequency', 'phase', 'bias', 'run_timeout'], \
    param_values: ['sine', 'tool_eef', '2', '1', '1', '1.5708', '0', '10']}"
```

莉萨如搜索并叠加位移：`plane=0` 表示 XY 搜索平面；`move_frame=tool` 表示位移相对工具坐标系，下例沿工具 Z 正方向叠加 0.005 m。搜索与位移的参数应按实际工具和工件调整。

```bash
ros2 action send_goal --feedback /arm_l/l/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_overlay_search', \
    param_keys: ['mode', 'toolset', 'plane', 'amplitude_one', 'frequency_one', \
                 'amplitude_two', 'frequency_two', 'phase_diff', 'move_offset', \
                 'move_frame', 'move_speed', 'move_zone', 'run_timeout'], \
    param_values: ['lissajous', 'tool_eef', '0', '1', '1', '2', '2', '0', \
                   '[0,0,0.005,0,0,0]', 'tool', '20', '0', '10']}"
```

#### `fc_force_move` 及叠加位移

`fc_force_move` 必须提供 `stiffness`、`desired_force` 和 `move_offset`，其中前两项与 `fc_cartesian_control` 相同。`control_type=1`；`frame_type=world`，也可传 `base`、`flange`、`tool` 或 `wobj`。

`fc_force_move` 和传入 `move_offset` 的 `fc_overlay_search` 共享以下参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `move_offset` | `fc_force_move` 必填 | `[dx,dy,dz,drx,dry,drz]`；位置 m、姿态增量度，不能全为 0 |
| `move_frame` | `base` | 位移相对 `base` 或 `tool` 坐标系 |
| `move_speed`、`move_zone` | `100`、`10` | 直线运动速度 mm/s、转弯区 mm |
| `move_elbow_deg` | 不指定 | 可选肘部角度，单位度 |

位移结束后力控仍会保持到取消或超时；Result 可能包含 `move_before`、`move_target`、`move_after`、`move_delta_mm` 等遥测，实际行程受力平衡影响。

力控叠加位移示例：在工具坐标系设置期望力，并沿工具 Z 正方向给出 0.005 m 的位移目标；`move_speed` 和 `move_zone` 控制这段位移，`run_timeout=10` 设置持续模式的时限。

```bash
ros2 action send_goal --feedback /arm_l/l/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_force_move', \
    param_keys: ['toolset', 'frame_type', 'stiffness', 'desired_force', 'move_offset', \
                 'move_frame', 'move_speed', 'move_zone', 'run_timeout'], \
    param_values: ['tool_eef', 'tool', '[1000,1000,500,500,500,500]', '[0,0,5,0,0,0]', \
                   '[0,0,0.005,0,0,0]', 'tool', '20', '0', '10']}"
```

### 观测 Topic

`<arm>/observation` 类型为 `assembly_interfaces/msg/Observation`，QoS 为 reliable：

| 字段 | 含义 |
| --- | --- |
| `header` | 时间戳和坐标系 |
| `joint_position[7]` | 关节角，rad；不足 7 轴补零 |
| `joint_effort[7]` | 关节力矩，Nm；无法获取或 UDP 模式下为零，零不一定是实测值 |
| `ee_pose[6]` | `[x,y,z,rx,ry,rz]`，m/rad |
| `gripper_position` | 夹爪位置；无数据或数据过期为 `-1`，吸盘使用 `0`/`1000` |

`observation_source=poll` 使用 `observation_hz`（节点默认 1 Hz）轮询；`udp` 仅支持 Realman，推送周期为 `udp_cycle × 5 ms`，`udp_ip` 和 `udp_port` 配置接收地址。设置 `observation_hz<=0` 可关闭观测发布。

```bash
ros2 topic echo /arm_l/l/observation
```

## 触觉传感器

启用传感器后，默认命名空间下的节点名是所选 profile 名称，例如 `tashan`。命名空间可在配置中修改。

| 接口 | 类型 | 参数或内容 |
| --- | --- | --- |
| `/sensor/<profile>/get_state` | `assembly_interfaces/srv/State` | `type=sensor_status` 返回运行状态、连接数和各设备状态；`type=sensor_config` 返回类型、数量和设备地址 |
| `/sensor/<profile>/sensor_data` | `assembly_interfaces/msg/Sensor` | `sensor_type`、`sensor_index=-1`、`data_json`；QoS reliable |

`data_json` 是按配置中 `sensors` 或 `ports` 的顺序排列的 JSON 数组；未取到数据的位置为 `null`。

```bash
ros2 service call /sensor/tashan/get_state assembly_interfaces/srv/State \
  "{type: 'sensor_status'}"
ros2 topic echo /sensor/tashan/sensor_data
```

## 相机

`<name>` 对应配置中 `cameras` 的键，例如 `usb`、`rs`。只有启用的相机发布话题，QoS 使用 `sensor_data`。

| Topic | 类型 | 内容 |
| --- | --- | --- |
| `/camera/<name>/color/h264` | `assembly_interfaces/msg/EncodedVideo` | USB 和 RealSense 彩色视频 |
| `/camera/<name>/color/camera_info` | `sensor_msgs/msg/CameraInfo` | 彩色相机参数 |
| `/camera/<name>/depth/image_raw/compressedDepth` | `sensor_msgs/msg/CompressedImage` | RealSense，RVL 无损深度 |
| `/camera/<name>/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | 仅 RealSense，深度相机参数 |

深度图单位为毫米，`0` 表示无效；深度图未对齐到彩色图。USB 的 `CameraInfo` 未标定。读取图像字节和流式传输的方法见 [FastAPI 接口](fastapi.md)。

### RVL 深度图

RVL 消息的 `format` 为 `16UC1; compressedDepth rvl`，每帧可独立解码。

在相机电脑运行以下示例，每 5 秒输出接收帧率和平均每帧大小。

```bash
python3 src/assembly_resources/examples/receive_rvl.py \
  --topic /camera/rs/depth/image_raw/compressedDepth --show
```

`--show` 在图形桌面显示实时深度图，近处偏红，远处偏蓝，无效像素为黑色。用 `--max-depth-mm 1500` 设置显示范围上限（默认 1500 毫米）。按 Q 或 Esc 退出。省略 `--show` 时只输出统计信息。

订阅回调中可直接读取毫米深度图和时间戳。

```python
from assembly_resources.video_codec import rvl

depth_mm = rvl.decode(bytes(msg.data))  # uint16，形状为 (height, width)
stamp = msg.header.stamp
```

### H.264 彩色视频

USB 和 RealSense 的彩色图像统一使用 H.264。`video_bitrate` 设置目标码率，单位为 bit/s。编码需要 PyAV 和 libx264，图像宽高须为偶数。

消息类型为 `assembly_interfaces/msg/EncodedVideo`：

| 字段 | 含义 |
| --- | --- |
| `header` | 相机读取图像时的 ROS 时间戳和坐标系 |
| `codec` | 编码格式，固定为 `h264` |
| `stream_id` | 视频流标识，流重启后会变化 |
| `sequence` | 编码帧序号 |
| `width`、`height` | 图像宽度和高度，单位为像素 |
| `keyframe` | 是否为关键帧 |
| `data` | 一帧 H.264 Annex-B 数据；关键帧包含 SPS 和 PPS |

接收端使用 `sensor_data` QoS；中途订阅或丢帧后需要等待关键帧再解码。跨设备使用时间戳时，需要同步系统时钟。

#### 远程订阅和解码

远程电脑需要 ROS、`assembly_interfaces` 和 PyAV，无需安装 `assembly_resources`。复制 `src/assembly_resources/examples/receive_h264.py` 后运行：

```bash
python3 receive_h264.py --topic /camera/rs/color/h264 --show
```

`--show` 使用 OpenCV 显示图像，需要图形桌面；不加此参数时只解码并打印帧信息。可在示例的 `_receive` 中使用 BGR 图像 `frame`、`msg.header.stamp` 和 `msg.header.frame_id` 接入采集逻辑。

#### 本地解码

`bash ./start.sh decoder:=true` 为已启用的相机发布 `/camera/<name>/color/decoded`。消息类型为 `sensor_msgs/msg/Image`，编码为 `bgr8`，保留输入时间戳和 `frame_id`。默认关闭。

#### WebRTC 网页预览

```bash
bash ./start.sh arms:=none webrtc:=true depth:=true
```

浏览器访问 `http://相机电脑IP:8088/`。彩色图直接转发 H.264。RealSense 深度图使用 RVL，按需订阅并显示为伪彩色（0–1.5 米，近红远蓝，无效值为黑色）。采集毫米深度值请订阅 ROS 深度话题。

`video.webrtc.enabled` 控制网页服务，`video.webrtc.depth` 控制深度预览，默认均关闭。`depth:=false` 可临时关闭深度预览，ROS 深度话题照常发布。监听地址和端口由 `video.webrtc.host` 和 `video.webrtc.port` 设置。相机电脑需安装 `aiortc>=1.15` 和 `aiohttp`。

服务使用 HTTP 信令和 WebRTC UDP，未配置 STUN/TURN 和登录认证，适用于可直接互通的可信局域网。

## EU 电机

`/eu_can/command` 和 `/eu_can/status` 均为 `std_msgs/msg/String`，`data` 是 JSON 字符串，QoS reliable。常用命令如下：

| `command` | 参数 | 作用 |
| --- | --- | --- |
| `enable` | 无 | 使能和恢复 |
| `control` | `position`：整数或字符串 | 移动到 INI `[positions]` 中该键对应的绝对位置 |
| `control_pulse` | `pulse`：整数 | 移动到指定绝对脉冲位置，须在配置的限位内 |
| `emergency_stop` | 无 | 停止并锁存急停 |
| `disable_release_brake` | 无 | 失能并松闸，关节可能自由下落 |

命令可带 `request_id` 关联状态事件。发布成功只表示命令已发出；应检查 `/eu_can/status` 的事件和遥测，如 `ok`、`communication_ok`、`error_code` 和 `position_reached`。完整协议和配置见 [EU 电机开发手册](../eu-motor/docs.md)。

```bash
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control\",\"position\":1}'"
ros2 topic echo /eu_can/status
```
