# assembly_resources — 接口文档

通过 HTTP 从无 ROS 主机调用资源节点，请参阅 [FastAPI 调用文档](fastapi.md)。

## 概述

`assembly_resources` 是汽车钥匙组装工作空间中的**硬件资源抽象层**，将机械臂、夹爪、触觉传感器封装为 ROS2 节点，通过通用的键值接口对外暴露。

```
编排层 (assembly_process)
  │  ros2 service/action call
  ▼
┌─────────────────────────┐    ┌──────────────────┐
│ ArmResourceNode         │    │ SensorResourceNode│
│  ~/execute   (Service)  │    │  ~/get_state      │
│  ~/get_state (Service)  │    │  ~/sensor_data    │
│  ~/stop      (Service)  │    └──────────────────┘
│  ~/observation (Topic)  │
│  ~/execute_action (Action)│
└─────────────────────────┘
  │ RokaeRobot / RealmanRobot
  │ DHPGEAGripper / IREG2Gripper
  ▼
[Rokae / Realman 机械臂 + 型号末端]
```

**设计特点**：所有接口使用统一的键值对传递参数（`param_keys` / `param_values`），新增命令不需要修改 `.srv` / `.action` 文件，只需在命令表中注册。

---

## 一、ArmResourceNode

**命名空间**：`/arm_r/r`（通过 launch 文件配置）

### 节点参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `type` | string | `rokae` | 机械臂类型：`rokae` / `realman` |
| `robot_ip` | string | `192.168.0.160` | 机械臂控制器 IP |
| `robot_port` | int | `8080` | Realman API2 端口 |
| `end_effector` | string | `none` | 末端型号：`dh_pgea` / `ir_eg2` / `suction` / `portable_suction` / `none` |
| `suction_port` | string | `/dev/ttyUSB0` | 吸盘串口设备路径 |
| `slave_addr` | int | `0x01` | DH 电爪从站地址 |
| `toolset` | string | `{}` | 自定义工具坐标系 JSON |
| `observation_hz` | float | `1.0` | 轮询模式的观测发布频率；设为 `0` 关闭观测。UDP 模式仅用于开关，频率由 `udp_cycle` 决定 |
| `observation_source` | string | `poll` | `poll` 主动查询；Realman 支持 `udp` 主动上报 |
| `udp_ip` | string | 空 | Realman UDP 接收机本地 IPv4；空值按到机械臂的路由选择 |
| `udp_port` | int | `8089` | Realman UDP 上报目标端口 |
| `udp_cycle` | int | `4` | Realman UDP 上报周期，单位为 5 ms |
| `gripper_poll_hz` | float | `2.0` | UDP 模式下夹爪独立查询频率 |
| `gripper_max_age` | float | `2.0` | UDP 模式下夹爪缓存最长有效时间，单位秒 |

### 1.1 `~/execute` — 同步命令 (Service)

**类型**：`assembly_interfaces/srv/Execute`

**请求/响应**：

```
# 请求
string command          # 命令名
string[] param_keys     # 参数键列表
string[] param_values   # 参数值列表（统一为 string）

# 响应
bool success
string message
string[] result_keys
string[] result_values
int32 error_code
```

> 所有命令都通过 `~/execute` 调用，格式如下：
>
> ```bash
> ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
>   "{command: '<命令名>', param_keys: [...], param_values: [...]}"
> ```

---

#### `enable` — 上电使能

**说明**：切换自动模式 → 上电 → 设置运动模式。所有运动命令的前置条件。

Realman 的 `enable` 是幂等操作：先读取实际电源状态，已上电时不会重复上电；如果当前不是真实模式才切换模式。成功后将本地 `is_enable` 置为 1，因此上层可以固定采用“先 enable 再移动”。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'enable'}"
```

---

#### `disable` — 下电

**说明**：断电并切换到手动模式。

Realman 的 `disable` 同样会先读取电源状态，已经断电时直接返回。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'disable'}"
```

---

### 急停与恢复

三个接口互相独立，按“普通运动停止 / 软急停 / 碰撞恢复”三种场景选择，不能互相替代：

| 命令 | 适用场景 | 停止方式 | 恢复方式 |
|------|----------|----------|----------|
| `stop` | 普通 moveJ / moveL / moveC 等运动 | 停止运动并清空队列，不断电 | 直接下发新运动，无需 `enable` |
| `soft_emergency_stop` | 需要立即触发软件急停 | Rokae 启动独立 SDK 进程下电；Realman 使用原生急停 | Realman 执行 `collision_recovery`；Rokae 重新执行 `enable` |
| `collision_recovery` | Realman 软件急停后，或控制器进入碰撞/急停锁定状态后 | 不执行停止动作，只解除锁定并恢复控制器状态 | 确认现场安全后执行 |

#### `stop` — 普通运动停止

**说明**：停止并清空当前运动队列（终止当前任务，下次运动全新开始），不断电、不处理力控、不切换模式。**不是暂停**，停止后原任务不会继续。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/stop assembly_interfaces/srv/Execute \
  "{command: 'stop'}"
```

#### `soft_emergency_stop` — 软急停

**说明**：Rokae 每次命令启动一个全新的、只负责急停的 SDK 子进程，使用新的 `xMateErProRobot` 连接执行下电和切换手动模式。服务返回只表示急停已触发，不等下电完成；`moveReset` 由后台线程在子进程结束后执行，用于清空主连接运动队列。Rokae 恢复前需要重新 `enable`。

以上为 Rokae 实现。Realman 使用自身 SDK：四代控制器调用 `rm_set_arm_emergency_stop(True)`；三代及以下先执行轨迹急停，再执行 `rm_set_arm_power(0)` 下电。Realman 通过 `collision_recovery` 解除急停并恢复上电、真实模式；`enable` 只负责正常上电和真实模式切换。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/stop assembly_interfaces/srv/Execute \
  "{command: 'soft_emergency_stop'}"
```

#### `collision_recovery` — 碰撞/软件急停恢复

**说明**：用于机械臂碰撞停止后的控制器恢复。对 Realman，它同时是 `soft_emergency_stop` 对应的恢复接口：解除急停状态、重新上电并切换到真实模式。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'collision_recovery'}"
```

---

#### `set_default_zone` — 设置默认转弯区

**说明**：设置全局默认转弯区，定义当前运动如何结束，以及两条轨迹之间过渡区域的大小。值越小轨迹越贴合编程路径，但衔接更接近停稳后再走下一段。

对同一个目标点有两种处理方式：

1. 停止点：运动到目标点时速度为 0，再执行下一条指令。
2. 过渡点：不会精确停在目标点，而是提前转向下一个目标，转弯路径会偏离编程路径。

该接口不对参数做范围限制，实际有效范围是 `0 ~ 200`。转弯百分比按半径划分为 4 档：

| zone | 转弯效果 |
|------|----------|
| `< 1` | `0`（fine，按停止点处理） |
| `1 ~ 20` | 10% |
| `20 ~ 60` | 30% |
| `> 60` | 100% |

**参数**：

| 参数 | 类型 | 默认值 | 范围 | 说明 |
|------|------|--------|------|------|
| `zone` | float | 10 | 0 ~ 200 | 转弯区半径 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'set_default_zone', param_keys: ['zone'], param_values: ['10']}"
```

---

#### `set_default_speed` — 设置默认运动速度

**说明**：设置全局默认运动速度，与 `set_adjust_speed_online` 配合使用。该接口不对参数做范围限制。末端线速度实际有效范围：协作臂 `5 ~ 4000` mm/s，工业臂 `5 ~ 7000` mm/s。当前机型按协作臂使用。

关节速度百分比按 `speed` 划分为 5 档：

| speed (mm/s) | 关节速度 |
|--------------|----------|
| `< 100` | 10% |
| `100 ~ 200` | 30% |
| `200 ~ 500` | 50% |
| `500 ~ 800` | 80% |
| `> 800` | 100% |

**参数**：

| 参数 | 类型 | 默认值 | 范围 | 说明 |
|------|------|--------|------|------|
| `speed` | float | 200 | 5 ~ 4000 | 末端线速度 (mm/s)，建议 100 ~ 1000 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'set_default_speed', param_keys: ['speed'], param_values: ['200']}"
```

---

#### `set_adjust_speed_online` — 动态调整速度倍率

**说明**：动态调整运动速率，实际速度 = speed × speed_ratio。

> ⚠️ **安全提示**：调整时只改这一个，不要与 `set_default_speed` 同时改！

**参数**：

| 参数 | 类型 | 默认值 | 范围 | 说明 |
|------|------|--------|------|------|
| `speed_ratio` | float | 0.3 | 0.01 ~ 1.0 | 速度倍率 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'set_adjust_speed_online', param_keys: ['speed_ratio'], param_values: ['0.2']}"
```

---

> 下列运动命令的 `speed`、`zone` 含义与 `set_default_speed` / `set_default_zone` 相同。不传时使用命令自己的默认值，不覆盖全局默认。

#### `move_absj` — 绝对关节运动

**说明**：关节空间运动，将机械臂移动到指定关节角。支持单点或批量传入多个关节位姿。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `joints` | float[6/7] | — | rad | 按机械臂实际轴数传入 6 或 7 个关节角度，支持批量 `[..],[..]` |
| `speed` | float | 500 | mm/s | 运动速度，见上方档位说明 |
| `zone` | float | 10 | mm | 转弯区半径，见上方档位说明 |

**示例**：

```bash
# 单点
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_absj', \
    param_keys: ['joints', 'speed', 'zone'], \
    param_values: ['[0,0,0,0,0,0,0]', '500', '10']}"

# 批量多点
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_absj', \
    param_keys: ['joints', 'speed', 'zone'], \
    param_values: ['[0,0,0,0,0,0,0], [1.57,1.57,-1.57,1.57,-1.57,0,0]', '500', '10']}"
```

---

#### `move_absj_offset` — 七轴关节增量运动

读取当前七个关节角，将每个增量分别相加，再调用 `move_absj` 执行关节运动。每次只接受一组七个值，单位与 `move_absj` 一样是**弧度**；正负号决定关节增减方向。Rokae 和七轴 Realman 均可使用，六轴机械臂不支持此命令。读取失败或关节数据无效时不会下发运动。

读取当前角度和下发目标是两个步骤，并非控制器内部原子操作；执行时应确保机械臂已停止，并避免其他客户端或程序同时下发运动。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `joints` | float[7] | — | 关节角增量 `[dj1, dj2, dj3, dj4, dj5, dj6, dj7]`，单位 rad |
| `speed` | float | 按机型默认值 | 复用 `move_absj` 的速度设置；Realman 输入 0–1000，映射到 SDK 的 1–100% |
| `zone` | float | 按机型默认值 | 复用 `move_absj` 的转弯区设置；Realman 为 0–100 的整数百分比 |

```bash
# 第一个关节增加 0.1 rad，其他关节不变
ros2 service call /arm_l/l/execute assembly_interfaces/srv/Execute \
  "{command: 'move_absj_offset', \
    param_keys: ['joints', 'speed', 'zone'], \
    param_values: ['[0.1, 0, 0, 0, 0, 0, 0]', '100', '0']}"
```

---

#### `move_j` — 笛卡尔关节运动

**说明**：笛卡尔空间位姿 → 关节运动。支持单点或批量传入多个点位。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `pose` | float[6] | — | m, rad | 位姿 `[x, y, z, rx, ry, rz]`，支持批量 |
| `speed` | float | 200 | mm/s | 运动速度，见上方档位说明 |
| `zone` | float | 10 | mm | 转弯区半径，见上方档位说明 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_j', \
    param_keys: ['pose', 'speed'], \
    param_values: ['[0.53466, 0.45143, 0, -1.5708, 0, -1.5708]', '500']}"
```

---

#### `move_l` — 笛卡尔直线运动

**说明**：从当前位置沿直线插补到目标位姿。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `pose` | float[6] | — | m, rad | 目标位姿 `[x, y, z, rx, ry, rz]` |
| `speed` | float | 100 | mm/s | 运动速度，见上方档位说明 |
| `zone` | float | 10 | mm | 转弯区半径，见上方档位说明 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_l', \
    param_keys: ['pose', 'speed'], \
    param_values: ['[0.5, -0.2, 0.1, 1.57, 0, 1.57]', '100']}"
```

---

#### `move_c` — 笛卡尔圆弧运动

**说明**：沿圆弧经过辅助点到达目标点。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `pose` | float[6] | — | m, rad | 圆弧终点 `[x, y, z, rx, ry, rz]` |
| `aux` | float[6] | — | m, rad | 圆弧辅助点（中间经过点） |
| `speed` | float | 100 | mm/s | 运动速度，见上方档位说明 |
| `zone` | float | 10 | mm | 转弯区半径，见上方档位说明 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_c', \
    param_keys: ['pose', 'aux', 'speed'], \
    param_values: ['[0.5011, -0.2704, -0.1675, 1.5383, -0.088, 2.5370]', \
                   '[0.5447, -0.368,  -0.0809, 1.5760,  0.0409, 2.0288]', \
                   '200']}"
```

---

#### `move_cf` — 笛卡尔全圆轨迹

**说明**：沿由三点（起点、辅助点、目标点）确定的圆形路径，执行指定角度的全圆运动。

> 参考：[珞石 SDK moveCF](https://docs.rokae.com/docs/SDK/sdk_assist?_highlight=movec#全圆轨迹movecf)

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `pose` | float[6] | — | m, rad | 目标点 `[x, y, z, rx, ry, rz]` |
| `aux` | float[6] | — | m, rad | 辅助点 |
| `angle` | float | 2 | rad | 全圆执行角度 |
| `speed` | float | 100 | mm/s | 运动速度，见上方档位说明 |
| `zone` | float | 10 | mm | 转弯区半径，见上方档位说明 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_cf', \
    param_keys: ['pose', 'aux', 'angle', 'speed'], \
    param_values: ['[0.5, -0.3, -0.15, 1.54, -0.09, 2.54]', \
                   '[0.55, -0.4, -0.1, 1.58, 0.04, 2.03]', \
                   '2', '100']}"
```

---

#### `move_sp` — 笛卡尔螺旋线轨迹

**说明**：从当前位置沿螺旋线移动到目标点。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `pose` | float[6] | — | m, rad | 终点位姿 `[x, y, z, rx, ry, rz]` |
| `r0` | float | 0.1 | m | 初始螺旋半径 |
| `rstep` | float | 0.05 | m/rad | 每旋转单位角度半径变化量 |
| `angle` | float | 1.0 | rad | 合计旋转角度 |
| `dir` | int | 1 | — | 旋转方向：`1` = 顺时针，`0` = 逆时针 |
| `speed` | float | 100 | mm/s | 运动速度，见上方档位说明 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_sp', \
    param_keys: ['pose', 'r0', 'rstep', 'angle', 'dir', 'speed'], \
    param_values: ['[0.5, -0.27, -0.17, 1.54, -0.09, 2.54]', \
                   '0.1', '0.05', '1.0', '1', '100']}"
```

---

#### `move_l_offset_xyz` — 直线位置增量运动（3 值）

**说明**：基于当前位置做直线位移，保持姿态不变。兼容旧命令名 `move_offset`，参数及行为相同。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `offset` | float[3] | — | m | 位移偏移 `[dx, dy, dz]` |
| `speed` | float | 按机型默认值 | 依机型而定 | Rokae 使用 mm/s；Realman 输入 0–1000，映射到 SDK 的 1–100% |
| `zone` | float | 按机型默认值 | 依机型而定 | Rokae 使用转弯区半径；Realman 使用 0–100 的整数百分比 |

**示例**：

```bash
# z 方向移动 2cm
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_l_offset_xyz', \
    param_keys: ['offset', 'speed'], \
    param_values: ['[0,0,0.02]', '100']}"
```

---

#### `move_l_offset_pose` — 直线位姿增量运动（6 值）

**说明**：基于当前工作坐标系下的位姿做直线运动，位移单位米，姿态增量单位**度**。姿态增量转换为弧度后，分别加到当前姿态的 RPY 欧拉角上；这不是绕某个坐标轴做旋转矩阵复合。Rokae 和 Realman 均支持此命令。Realman 读取当前位姿后计算目标，再调用直线运动接口；这两个步骤不是控制器内部的原子操作，应避免其他运动同时改变位姿。每次仅接受一组偏移。兼容旧命令名 `move_offset_2`，参数及行为相同。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `offset` | float[6] | — | m, ° | 位姿偏移 `[dx, dy, dz, drx, dry, drz]` |
| `speed` | float | 100 | 依机型而定 | Rokae 使用 mm/s；Realman 输入 0–1000，映射到 SDK 的 1–100% |
| `zone` | float | 10 | 依机型而定 | Rokae 使用转弯区半径；Realman 使用 0–100 的整数百分比 |

**示例**：

```bash
# x 方向旋转 5°
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'move_l_offset_pose', \
    param_keys: ['offset', 'speed'], \
    param_values: ['[0,0,0,5,0,0]', '100']}"
```

---

#### `enable_drag` — 打开拖拽

**说明**：进入拖拽模式，可手动拖动机械臂。

**参数**：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `space` | int | 0 | 拖动空间：`0` = 轴空间，`1` = 笛卡尔空间 |
| `type` | int | 2 | 拖动类型：`0` = 仅平移，`1` = 仅旋转，`2` = 自由拖拽 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'enable_drag', param_keys: ['space', 'type'], param_values: ['0', '2']}"
```

---

#### `disable_drag` — 关闭拖拽

**说明**：退出拖拽模式。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'disable_drag'}"
```

---

#### `set_toolset` — 切换坐标系

**说明**：切换到控制器中已定义的工具 / 工件坐标系。

Realman 分别调用 `rm_change_tool_frame(tool_name)` 和 `rm_change_work_frame(wobj_name)`，名称必须已经存在于控制器中；不同控制器的默认名称可能不同，建议显式传入。

**参数**：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `tool_name` | string | `tool0` | 工具坐标系名称 |
| `wobj_name` | string | `wobj0` | 工件坐标系名称 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'set_toolset', \
    param_keys: ['tool_name', 'wobj_name'], \
    param_values: ['tool0', 'wobj0']}"
```

---

#### `set_custome_toolset` — 设置自定义坐标系

**说明**：自定义工具坐标系，不会持久化到控制器。

**参数**：

| 参数 | 类型 | 默认值 | 单位 | 说明 |
|------|------|--------|------|------|
| `ref` | float[6] | — | m, rad | 参考坐标系位姿 |
| `end` | float[6] | — | m, rad | 末端坐标系位姿 |
| `load_mass` | float | (无) | kg | 末端负载质量 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'set_custome_toolset', \
    param_keys: ['tool_name', 'ref', 'end', 'load_mass'], \
    param_values: ['tool_1', '[0,0,0,0,0,0]', '[0,0,0,0,0,0]', '0.5']}"
```

---

#### `set_eef_toolset` — 恢复末端坐标系

**说明**：设置机械臂末端坐标系。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'set_eef_toolset'}"
```

---

#### `set_base_toolset` — 恢复基坐标系

**说明**：设置机械臂基坐标系，等价于 `set_toolset(tool0, wobj0)`。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'set_base_toolset'}"
```

---

#### `eef_open` — 末端打开

**说明**：通用末端接口。
- `dh_pgea`：张开（默认力矩 30，速度 10）
- `ir_eg2`：调用 Realman SDK 释放夹爪
- 吸盘：开始吸气

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'eef_open'}"
```

---

#### `eef_close` — 末端关闭

**说明**：通用末端接口。
- `dh_pgea`：闭合（默认力矩 30，速度 10）
- `ir_eg2`：调用 Realman SDK 执行持续力控夹取
- 吸盘：暂停吸气

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'eef_close'}"
```

---

#### `gripper_move` — 电爪运动

**说明**：Rokae DH 电爪专用的位置/力矩/速度接口。Realman 因时夹爪使用 `eef_close` 做持续力控夹取、`eef_open` 做释放，不通过此接口控制。

**参数**：

| 参数 | 类型 | 默认值 | 范围 | 说明 |
|------|------|--------|------|------|
| `trq` | int | 20 | 20 ~ 100 | 力矩（力度） |
| `position` | int | 0 | 0 ~ 1000 | 目标位置 |
| `speed` | int | 10 | 1 ~ 100 | 运动速度 |

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'gripper_move', \
    param_keys: ['trq', 'position', 'speed'], \
    param_values: ['30', '500', '50']}"
```

---

#### `suction_jog` — 吸盘点动

**说明**：吸盘专用接口。**TODO（未实现）**。

**参数**：无

---

#### `calibrate_force_sensor` — 力传感器标定

**说明**：力矩传感器标定（全部轴）。**力控操作前必须执行**，否则力控的力读数不准确。

**参数**：无

**示例**：

```bash
ros2 service call /arm_r/r/execute assembly_interfaces/srv/Execute \
  "{command: 'calibrate_force_sensor'}"
```

> **注意**：
> - 标定前需通过 `set_eef_toolset` / `set_toolset` 设置正确的工具坐标系与**负载**，否则影响标定结果准确性
> - 标定过程约 100ms，SDK 不阻塞；本接口阻塞等待约 3 秒后返回
> - 建议在机械臂静止、末端无接触的状态下标定

---

### 1.2 `~/stop` — 紧急停止 (Service)

**类型**：`assembly_interfaces/srv/Execute`

**说明**：独立回调组，**可在机械臂运动或力控阻塞时立即响应**，无需等待 `~/execute` 完成。`stop` 和 `soft_emergency_stop` 都必须走这个服务，不能走 `~/execute`。

**命令**：

| command | 效果 |
|---------|------|
| `stop` | 停止普通运动并清空队列，不断电 |
| `soft_emergency_stop` | Rokae 启动独立 SDK 进程下电；Realman 调用原生软件急停或下电回退 |

**示例**：

```bash
ros2 service call /arm_r/r/stop assembly_interfaces/srv/Execute "{command: 'stop'}"
ros2 service call /arm_r/r/stop assembly_interfaces/srv/Execute "{command: 'soft_emergency_stop'}"
```

---

### 1.3 `~/get_state` — 状态查询 (Service)

**类型**：`assembly_interfaces/srv/State`

**请求/响应**：

```
# 请求
string type    # 查询类型

# 响应
bool success
string message
string[] state_keys
string[] state_values
```

> 所有状态查询都通过 `~/get_state` 调用，格式如下：
>
> ```bash
> ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: '<查询类型>'}"
> ```

#### `joints` — 关节角度

**说明**：按机械臂实际轴数获取 6 或 7 个关节角度。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `j1` ~ `jN` | `N` 等于控制器实际上报轴数，单位弧度 |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'joints'}"
```

---

#### `cartesian` — 笛卡尔位姿

**说明**：获取末端笛卡尔位姿。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `x`, `y`, `z` | 末端位置（米） |
| `rx`, `ry`, `rz` | 末端姿态（弧度） |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'cartesian'}"
```

---

#### `wrench` — 六轴力矩

**说明**：获取末端六轴力 / 力矩。数据来自 SDK `getEndTorque`，坐标系为 **flange（法兰）坐标系**。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `fx`, `fy`, `fz` | 力（N），flange 坐标系 |
| `mx`, `my`, `mz` | 力矩（N·m），flange 坐标系 |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'wrench'}"
```

> 注意：力控条件（`force_range`）判断使用工具坐标系下的力，若 `tool_eef` 工具坐标系相对法兰系有旋转，`wrench` 的数值与条件判断的力不直接对应，需要自行换算。

---

#### `robot_status` — 运行状态

**说明**：获取机械臂运行状态、操作模式、电源状态。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `operation_state` | 运行状态 |
| `operate_mode` | 操作模式 |
| `power_state` | 电源状态 |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'robot_status'}"
```

---

#### `get_toolset` — 当前坐标系

**说明**：获取当前坐标系名称、位姿及负载信息。

Realman 返回 `tool_name`、`end`、`load_mass`。Realman 没有 Rokae 那种独立的 `ref` 坐标系，因此不返回 `ref`；当前工具位姿映射到 `end`，`load_mass` 仅包含 `mass`。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `toolset_data` | 坐标系名称、位姿、负载等 |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'get_toolset'}"
```

---

#### `get_eef_type` — 末端类型

**说明**：通用接口，获取末端类型。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `eef_type` | `dh_pgea` / `ir_eg2` / `suction` / `portable_suction` / `none` |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'get_eef_type'}"
```

---

#### `get_eef_status` — 末端状态

**说明**：通用接口，获取末端状态。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `eef_status` | 末端状态 |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'get_eef_status'}"
```

---

#### `get_eef_position` — 末端位置

**说明**：通用接口，获取末端位置。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `eef_position` | 末端位置 |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'get_eef_position'}"
```

---

#### `get_gripper_status` — 夹爪状态

**说明**：夹爪专用，获取夹持状态。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `gripper_status` | 0=运动中, 1=到达位置, 2=夹住物体, 3=物体掉落 |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'get_gripper_status'}"
```

---

#### `get_gripper_position` — 夹爪位置

**说明**：夹爪专用，获取电爪实时位置。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `gripper_position` | 电爪实时位置（0 ~ 1000） |

**示例**：

```bash
ros2 service call /arm_r/r/get_state assembly_interfaces/srv/State "{type: 'get_gripper_position'}"
```

---

### 1.4 `~/observation` — 训练观测 (Topic)

**类型**：`assembly_interfaces/msg/Observation`

**说明**：发布机械臂观测供数据采集使用。轮询模式依次查询各项状态；Realman UDP 模式在每个有效 UDP 状态包到达时发布，关节角和末端位姿来自同一个包。不同数据源的采样时间不保证严格对齐。

```
std_msgs/Header header
float64[7] joint_position     # 关节角，弧度
float64[7] joint_effort       # 关节力矩，Nm
float64[6] ee_pose            # x y z rx ry rz，米/弧度
int32 gripper_position        # 夹爪位置；吸盘 0/1000；未知或过期为 -1
```

当前左臂 Realman profile 使用 `observation_source: udp`，`udp_cycle: 4` 即请求 20 ms 上报周期（约 50 Hz）。SDK 必须以三线程模式运行，启动时会修改机械臂控制器的 UDP 上报目标；如果其他程序也依赖原目标，请协调该配置。退出节点不会恢复或关闭控制器的上报配置。SDK 回调是进程级的，每个 Realman 节点须使用独立进程和 UDP 端口（当前 launch 为每个节点创建独立进程）。`udp_ip` 是运行资源节点的电脑地址，不是机械臂地址；自动选路不符合实际网络时，请在 profile 中显式填写该电脑的机械臂网口 IPv4，并确保防火墙允许该 UDP 端口。

UDP 模式下 `header.stamp` 是本机收到并处理 UDP 包时的 ROS 时间，并非控制器采样时间。上报中断时不会重复发布旧观测，超过 3 秒没有有效包会记录警告，恢复后继续发布。Realman 尚未接入力矩，`joint_effort` 填零，不代表测得零力矩。ROS 话题仍使用可靠 QoS、队列深度 10；UDP 和 ROS 的实际送达率及延迟需要在目标网络测量。

当前 SDK 的 UDP 结构没有明确对应 IR EG2 的 `actpos` 字段，不能确认其通用末端字段就是该夹爪位置。因此 UDP 模式下仍通过 `rm_get_gripper_state` 以 `gripper_poll_hz` 独立查询并缓存 `actpos`。当前左臂配置请求每秒 50 次查询（20 ms 一次），`gripper_max_age: 0.1` 表示从查询开始计算，超过 100 ms 或尚未查询成功时填 `-1`；响应过慢也会过期。实际查询速率取决于 SDK、控制器和其他查询，超过 observation 的 UDP 频率也无法增加 observation 内夹爪值的发布频率。夹爪值和 UDP 状态并非同时采样，`header.stamp` 也不是夹爪采样时间；控制器内部的夹爪数据更新延迟未知，因此 100 ms 不是对实际采样年龄的保证。

资源节点约每 10 秒将一条 `Gripper polling` 统计写入 `logs/assembly_resources.log`，不输出到终端。统计包含成功查询次数/秒、在缓存有效期内完成的查询次数/秒、查询平均及最大耗时、失败次数和因状态查询锁被占用而跳过的次数。`ros2 topic hz` 只能反映 observation 发布频率，不能用来判断夹爪的实际更新频率。调高查询频率会增加 SDK 和控制器负载；若实际速率不足、超时或影响其他命令，应降低 `gripper_poll_hz` 并结合设备实测调整 `gripper_max_age`。

`gripper_position` 是位置数值而非开关状态，不能仅把 `3` 当作“打开”或“关闭”；如需根据位置二值判断，需按实际夹爪的开闭位置和允许误差标定阈值，中间位置或夹持物体时应保留为非完全打开/关闭。SDK 的夹爪查询结果还提供 `mode`，可区分完全张开、完全闭合、运动中等状态；当前 observation 没有包含 `mode`。

**示例**：

```bash
ros2 topic echo /arm_l/l/observation
ros2 topic hz /arm_l/l/observation
ros2 bag record /arm_l/l/observation
```

---

### 1.5 `~/execute_action` — 长耗时动作 (Action)

**类型**：`assembly_interfaces/action/Execute`

**说明**：长耗时流程通过 Action 调用，避免阻塞普通 `~/execute` Service。当前支持笛卡尔力控和搜索运动流程。

#### `fc_cartesian_control` — 笛卡尔力控

**说明**：通过 Action 执行笛卡尔力控。`ForceController` 负责把任务参数转换为 SDK 调用步骤并在结束时执行清理；Action 层负责 cancel 和运行超时。无论正常完成、失败或取消，都会调用清理步骤（包括 `fcStop`，必要时关闭力控监控）。

支持两种模式：

- **持续模式**（默认，`enable_condition=0`）：不设置终止条件，默认运行 60 秒后自动停止并返回 `error_code=-3`；可通过 `run_timeout` 修改，设为 `0` 时持续到 Action cancel 或软急停；
- **条件模式**（`enable_condition=1`）：设置力条件，力超出/进入指定范围（由 `is_inside` 决定）后 `waitCondition` 返回，Action 正常结束。

> `ForceController` 复用父实例的 SDK 连接。条件模式的等待在后台线程运行，主协程只负责轮询 cancel、控制器错误和超时。

**参数**：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `toolset` | string | `tool_eef` | 工具坐标系名称，仅支持 `tool0` / `tool_eef` |
| `frame_type` | string | 自动匹配 | `tool0` 自动使用 `base`；`tool_eef` 自动使用 `tool`。显式传入时必须与该映射一致 |
| `control_type` | int | `1` | 阻抗控制类型：`0` = 关节阻抗，`1` = 笛卡尔阻抗 |
| `stiffness` | float[6] | — | 笛卡尔刚度，必传。接触方向刚度建议 > 0，否则力控维持期望力、不会因压入加深而增力 |
| `desired_force` | float[6] | — | XYZ 期望力 (N) 与 ABC 期望力矩 (Nm)，必传 |
| `enable_condition` | int | `0` | 是否启用力终止条件：`1` = 启用，`0` = 持续运行 |
| `force_range` | float[6] | — | 力限制 `[Xmin,Xmax,Ymin,Ymax,Zmin,Zmax]` (N)。**条件模式必传**，持续模式忽略 |
| `is_inside` | int | `1` | 条件满足方向：`1` = **超出**范围停止等待（力超限停）；`0` = **进入**范围停止等待 |
| `condition_timeout` | float | `20` | SDK 终止条件超时（1 ~ 600 秒），超时后 `waitCondition` 返回 |
| `run_timeout` | float | `60` | 持续模式总运行时限（秒）；超时自动停止并以错误码 `-3` 返回，设为 `0` 表示无限运行 |

> 力控安全参数（关节最大速度/动量/动能、笛卡尔最大速度、阻抗限速/限力）由 `RokaeRobot` 在初始化时统一配置为珞石官方 Demo 默认值，在每次力控的 `fcStart` **之前**下发；当前**不通过** Action 参数传入。

**示例**：

```bash
# 使用默认参数发送力控 Action（toolset 取节点配置），并显示阶段反馈
ros2 action send_goal --feedback \
  /arm_r/r/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_cartesian_control', \
    param_keys: ['stiffness', 'desired_force'], \
    param_values: ['[1000,1000,0,500,500,500]', '[0,0,5,0,0,0]']}"

# tool_eef：自动使用节点配置的自定义 TCP，frame_type 自动为 tool
ros2 action send_goal --feedback \
  /arm_r/r/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_cartesian_control', \
    param_keys: ['toolset', 'control_type', 'stiffness', 'desired_force'], \
    param_values: ['tool_eef', '1', \
                   '[1000,1000,0,500,500,500]', '[0,0,5,0,0,0]']}"

# tool0：自动使用 base 作为力控参考坐标系
ros2 action send_goal --feedback \
  /arm_r/r/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_cartesian_control', \
    param_keys: ['toolset', 'control_type', 'stiffness', 'desired_force'], \
    param_values: ['tool0', '1', '[1000,1000,0,500,500,500]', \
                   '[0,0,5,0,0,0]']}"

# 条件模式：以 4N 力前进，Fz 超出 [-8, 8] 时停止等待、Action 正常结束
# is_inside=1 表示"超出范围时停止等待"（力超限停）
ros2 action send_goal --feedback \
  /arm_r/r/execute_action \
  assembly_interfaces/action/Execute \
  "{command: 'fc_cartesian_control', \
    param_keys: ['toolset', 'frame_type', 'control_type', \
                 'stiffness', 'desired_force', 'enable_condition', \
                 'force_range', 'is_inside', 'condition_timeout'], \
    param_values: ['tool_eef', 'tool', '1', \
                   '[1000,1000,0,500,500,500]', \
                   '[0,0,4,0,0,0]', \
                   '1', \
                   '[-20,20,-20,20,-8,8]', \
                   '1', \
                   '20']}"
```

> **is_inside 语义**（SDK 原文）：`true` - 超出限制条件时停止等待；`false` - 符合限制条件时停止等待。
> 即"力超过 `force_range` 才停"用 `is_inside=1`；"力进入范围就停"用 `is_inside=0`。
> 注意期望力与阈值不要过于接近：期望 5N、阈值 8N 时，若接触方向刚度为 0，力控会维持 5N 而无法到达 8N 触发条件。

**取消 / 停止**：

- **Action cancel**：客户端发送标准 ROS2 Action Cancel 请求。取消流程调用 `ForceController.stop()`（`fcStop` + 关闭监控），不调用普通运动的 `stop()` / `moveReset()`。
- **软急停**：当 Action cancel 无法打断力控时调用 `soft_emergency_stop`；Realman 通过 `collision_recovery` 恢复，Rokae 重新执行 `enable`。
- `stop` 只用于普通运动停止，不处理力控。
- 持续模式默认在 `run_timeout=60` 秒后自动停止；设为 `0` 时没有自动结束条件，只能通过上述两种方式结束。
- `run_timeout` 是 ROS Action 总运行时限；`condition_timeout` 只用于 SDK 条件等待，两者语义不同。
- 控制器上报错误时，Action 会主动停止，并在结果中返回控制器日志、详细信息和修复建议。

**反馈**：

| `status` | `progress` | 说明 |
|----------|------------|------|
| `configuring` | `0.0` | 配置力控参数 |
| `running` | `0.5` | 力控已启动，等待终止条件 / cancel / stop |
| `stopping` | `0.5` | 收到取消 / 停止请求，正在停止 |

---

#### `fc_overlay_search` — 力控搜索运动

**说明**：通过独立 Action 命令执行正弦或莉萨如搜索。该命令与
搜索运动使用同一个任务步骤执行器：准备安全参数和 overlay 参数后启动，结束时按顺序执行 `stopOverlay`、关闭监控和 `fcStop`。搜索持续运行，直到 Action cancel、统一 `~/stop` 或运行超时。

**参数**：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `mode` | string | `sine` | `sine` 或 `lissajous` |
| `toolset` | string | `tool_eef` | `tool0` 或 `tool_eef` |
| `line_dir` | int | `2` | 正弦参考轴：0=X，1=Y，2=Z |
| `amplitude` | float | `2` | 正弦幅值 |
| `frequency` | float | `1` | 正弦频率 (Hz) |
| `phase` | float | `0` | 正弦相位，范围 `[0, pi]` |
| `bias` | float | `0` | 正弦偏置 |
| `plane` | int | `1` | 莉萨如平面：0=XY，1=XZ，2=YZ |
| `amplitude_one/two` | float | `2/4` | 莉萨如两个方向的幅值 |
| `frequency_one/two` | float | `1/2` | 莉萨如两个方向的频率 (Hz) |
| `phase_diff` | float | `0` | 莉萨如相位差，范围 `[0, pi]` |
| `joint_max_vel` | float[7] | SDK Demo 默认值 | 关节最大速度 |
| `cartesian_max_vel` | float[6] | SDK Demo 默认值 | 笛卡尔最大速度 |
| `run_timeout` | float | `60` | 搜索总运行时限（秒）；超时返回 `-3`，设为 `0` 表示无限运行 |

**正弦搜索示例**：

```bash
ros2 action send_goal --feedback \
  /arm_r/r/execute_action assembly_interfaces/action/Execute \
  "{command: 'fc_overlay_search', \
    param_keys: ['mode', 'toolset', 'line_dir', 'amplitude', 'frequency', 'phase', 'bias'], \
    param_values: ['sine', 'tool_eef', '2', '2', '1', '1.5708', '0']}"
```

**莉萨如搜索示例**：

```bash
ros2 action send_goal --feedback \
  /arm_l/l/execute_action assembly_interfaces/action/Execute \
  "{command: 'fc_overlay_search', \
    param_keys: ['mode', 'toolset', 'plane', 'amplitude_one', 'frequency_one', \
                 'amplitude_two', 'frequency_two', 'phase_diff'], \
    param_values: ['lissajous', 'tool_eef', '1', '2', '1', '4', '2', '0']}"
```

SDK 启动顺序为：安全参数 → `fcMonitor(True)` → `fcInit(tool)` →
`setControlType(1)` → overlay 参数 → `fcStart` → `startOverlay`。停止顺序为
`stopOverlay` → `fcMonitor(False)` → `fcStop`。

**可选：叠加位移（边搜索边位移）**

传入 `move_offset` 即在搜索运行中再下发一条 MoveL 到达「当前位姿 + 位移量」——
这是官方 `fcOverlay` 的力位混合做法（`startOverlay` **之后**再下发位置指令）：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `move_offset` | float[6] | 不传则不叠加位移 | `[dx,dy,dz,drx,dry,drz]`，**位置单位米、姿态单位度**；不能全为 0 |
| `move_frame` | string | `base` | 位移量的解释坐标系：`base`＝基座/世界系；`tool`＝工具坐标系 |
| `move_speed` | float | `100` | MoveL 速度 (mm/s) |
| `move_zone` | float | `10` | MoveL 定位精度 (mm) |
| `move_elbow_deg` | float | 不指定 | 可选，肘部角 (度) |

- 位移过程中搜索持续叠加；位移走完后**搜索继续**，直到 Action cancel 或 `run_timeout` 到点
- `move_frame='tool'` 时位移量按**当前姿态**旋转到基座系（`T = T_cur · T_delta`），
  因此"沿工具 Z 压入 N 毫米"在任意姿态下都成立；`base`（默认）则直接沿基座轴移动
- 结果额外回传：`move_delta_mm`（实际行程 mm）、`move_before`、`move_after`、`move_wait_s`
- 到位等待上限 30 s（`move_wait_timeout`），期间每 50 ms 轮询 `operationState`，可被 stop 打断

**正弦搜索 + 压入 5 mm 示例**：

```bash
ros2 action send_goal --feedback \
  /arm_r/r/execute_action assembly_interfaces/action/Execute \
  "{command: 'fc_overlay_search', \
    param_keys: ['mode', 'toolset', 'line_dir', 'amplitude', 'frequency', 'phase', 'bias', 'move_offset'], \
    param_values: ['sine', 'tool_eef', '2', '2', '1', '1.5708', '0', '[0,0,0.005,0,0,0]']}"
```

**上位机界面**：3Dimg 力控面板 →「力控搜索」→ 勾选「叠加位移」。

#### `fc_force_move` — 力控叠加位移（力位混合）

**说明**：在笛卡尔阻抗力控下叠加一段**相对位移**——即"压着某个方向走一段"。流程：
力控初始化（`explicit_frame=True`，默认 `world` 坐标系，不受 toolset → frame 映射约束）
→ `fcStart` → `setCartesianDesiredForce` → 下发一条 MoveL 到「当前位姿 + `move_offset`」
→ 保持力控，直到 Action cancel、统一 `~/stop` 或运行超时。

> 力控模式下位置只是"参考"，**实际行程由力平衡决定，不一定等于设定值**；
> 到位后通过结果字段回传实际行程遥测。

**参数**：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `toolset` | string | `tool_eef` | `tool0` 或 `tool_eef` |
| `frame_type` | string | `world` | `world` / `base` / `tool`；`explicit_frame`，不随 toolset 推导 |
| `control_type` | int | `1` | 1=笛卡尔阻抗，0=关节阻抗 |
| `stiffness` | float[6] | 必填 | 刚度 XYZ / ABC |
| `desired_force` | float[6] | 必填 | 期望力 / 力矩 (N / Nm) |
| `move_offset` | float[6] | 必填 | `[dx,dy,dz,drx,dry,drz]`，**位置单位米、姿态单位度**；不能全为 0 |
| `move_frame` | string | `base` | 位移量的解释坐标系：`base`＝基座/世界系；`tool`＝工具坐标系 |
| `move_speed` | float | `100` | MoveL 速度 (mm/s) |
| `move_zone` | float | `10` | MoveL 定位精度 (mm) |
| `move_elbow_deg` | float | 不指定 | 可选，肘部角 (度) |
| `run_timeout` | float | `60` | 总运行时限 (秒)；`0` 表示无限运行 |

**结果字段**：`move_delta_mm`（实际行程，mm）、`move_before` / `move_after`（到位前后位姿）、
`move_wait_s`（等待到位耗时）。

**示例**（沿 Z 压入 5 mm 并保持 10 N）：

```bash
ros2 action send_goal --feedback \
  /arm_r/r/execute_action assembly_interfaces/action/Execute \
  "{command: 'fc_force_move', \
    param_keys: ['toolset', 'frame_type', 'move_offset', 'desired_force', 'stiffness', 'run_timeout'], \
    param_values: ['tool_eef', 'world', '[0,0,0.005,0,0,0]', '[0,0,10,0,0,0]', '[500,500,0,500,500,500]', '10']}"
```

**前置条件**：

- 已 `enable` 且电机上电，否则 `fcInit` 返回 `-17 motor power state unsupported operation`
- **力传感器已校准**（力控前必须执行，阻塞约 3 秒，需先设置正确的 toolset 负载）
- 结束方式：Action cancel 或统一 `~/stop`（`~/stop` 走独立回调组，运动中也能抢占）

**上位机界面**：3Dimg 力控面板 →「力控叠加位移」标签页（位移量 XYZ 填米、RPY 填度）。

---
## 二、SensorResourceNode（触觉传感器）

**命名空间**：`/sensor/xx`

### 节点参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `sensor_type` | string | — | 传感器类型 `mx` / `tashan` |
| `ports` | string[] | — | MX 串口路径列表 |
| `sensors` | string[] | — | Tashan PCA/地址列表 |
| `publish_hz` | float | 50.0 | 扫描及消息发布频率 |

**`ports` 详情**：

- **tashan**：使用 `sensors` 参数传入四个传感器的板卡位置关系，如 `['2,0x36', '2,0x6d', '3,0x36', '3,0x6d']`
- **mx**：使用 `ports` 参数传入串口路径列表，如 `['/dev/ttyUSB0', '/dev/ttyUSB1']`

### 2.1 `~/get_state` — 状态查询 (Service)

**类型**：`assembly_interfaces/srv/State`

#### `sensor_status` — 传感器连接状态

**说明**：查询各传感器连接状态。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `is_running` | 是否运行中 |
| `connected_count` | 已连接数量 |
| `sensor_0`… | 各传感器状态 |

**示例**：

```bash
ros2 service call /sensor/tashan/get_state assembly_interfaces/srv/State \
  "{type: 'sensor_status'}"
```

---

#### `sensor_config` — 传感器配置

**说明**：查询传感器配置信息。

**返回字段**：

| state_key | 说明 |
|-----------|------|
| `sensor_count` | 传感器数量 |
| `sensor_0`… | 各传感器配置 |

**示例**：

```bash
ros2 service call /sensor/tashan/get_state assembly_interfaces/srv/State \
  "{type: 'sensor_config'}"
```

### 2.2 `~/sensor_data` — 传感器数据 (Topic)

**类型**：`assembly_interfaces/msg/Sensor`

**说明**：传感器数据发布话题。

**字段**：

```
string sensor_type      # "tashan" / "mx"
int32  sensor_index     # -1 表示批量数据
string data_json        # 一次完整扫描的 JSON 数组
```

`data_json` 是与 `ports` 顺序一致的固定槽位数组，本轮没有数据的传感器对应 `null`：

```json
[
  {
    "sensorIndex": 0,
    "channelCapData": [],
    "nf": [],
    "tf": [],
    "tfDir": [],
    "sProxCapData": [],
    "mProxCapData": [],
    "pointNf": [],
    "pointTf": [],
    "pointTfDir": [],
    "config": {}
  },
  null,
  null,
  null
]
```

订阅端使用 `json.loads(msg.data_json)` 解析，应忽略不认识的属性以兼容后续新增传感器字段。

**示例**：

```bash
ros2 topic echo /sensor/tashan/sensor_data
```

---

### 2.3 相机资源节点

相机与触觉传感器可以同时运行。相机节点和机械臂资源节点独立发布话题，图像不进入机械臂的 `~/observation` 消息。每个启用的相机启动一个独立的 `camera_resource_node`，图像使用 ROS 标准的 `sensor_msgs/msg/CompressedImage`，无需将图像编码到触觉传感器的 JSON 中。

#### 配置和启动

编辑 `src/assembly_resources/config/default.yaml` 的 `cameras`，使用 `enabled` 控制相机是否启动。USB 相机的 `device` 可以设置为稳定的 `/dev/v4l/by-id/...` 路径；RealSense 多设备时填写 `serial_number`（按字符串填写）。节点名称取配置里的相机名，可以添加更多同结构的相机配置。当前配置中两个相机均已启用。

```yaml
cameras:
  usb:
    enabled: true
    type: usb
    device: /dev/video0
    width: 640
    height: 480
    fps: 30
    frame_id: usb_camera_optical_frame
    jpeg_quality: 80
  rs:
    enabled: true
    type: realsense
    serial_number: ''
    width: 640
    height: 480
    fps: 30
    frame_id: rs_optical_frame
    jpeg_quality: 80
    png_compression: 3
```

需要 ROS 2 Humble 的 `sensor_msgs`、Python NumPy 和 OpenCV；RealSense 还需要为运行 ROS 节点的 Python 安装与设备兼容的 `pyrealsense2` 和必要的设备访问权限。此依赖不会随工作空间自动安装。修改配置后重新启动：

```bash
source /opt/ros/humble/setup.bash
colcon build --packages-up-to assembly_resources --symlink-install
source install/setup.bash
ros2 launch assembly_resources resources.launch.py
```

实际设备不支持指定的 RealSense 分辨率或帧率、无法连接或缺少依赖时，相应相机节点会报错退出。USB 相机的分辨率和帧率是向驱动提出的请求，实际规格以图像消息的尺寸和实际发布频率为准。设备路径、序列号或 USB 带宽不合适也会导致连接或读取失败。

#### 选择和排查 USB 相机设备

`/dev/videoN` 的编号可能随插拔和启动顺序变化。推荐先查看稳定的设备链接，再确认它对应普通 USB 相机的视频采集接口，而不是 RealSense 或其他非采集接口：

```bash
ls -l /dev/v4l/by-id/
v4l2-ctl --list-devices
v4l2-ctl --device=/dev/videoN --all  # 将 N 换成实际编号，查看设备能力
```

`v4l2-ctl` 由 `v4l-utils` 提供。同一相机可能有多个视频节点，应选支持视频采集的节点，不能假定 `video-index0` 一定可用。将确认后的 `/dev/v4l/by-id/...` 路径写入 `cameras.usb.device` 可长期使用；如果没有 `by-id` 链接，可查看 `/dev/v4l/by-path/`，它依赖相机连接的 USB 插口。

也可以在每次启动时临时指定设备（以下编号仅为示例，需替换为实际设备或 `/dev/v4l/by-id/...` 路径）：

```bash
ros2 launch assembly_resources resources.launch.py usb_device:=/dev/video2
```

`usb_device` 只覆盖配置名为 `usb` 且类型为 `usb` 的已启用相机，不会修改配置文件或自动启用相机，也不影响其他相机。更改设备后需停止原进程再重新启动；修改启动文件后先按上面的构建命令重新构建并加载环境。

如果仍提示无法打开设备，检查实际节点是否存在、当前用户是否有读写权限，以及是否被其他进程占用：

```bash
ls -l /dev/videoN
test -r /dev/videoN && test -w /dev/videoN && echo '当前用户有读写权限'
fuser -v /dev/videoN
```

将 `N` 换成实际编号。按检查结果处理设备连接、权限或占用问题；不要用 `chmod 777` 作为权限配置方案。

#### 话题和数据约定

| 默认节点 | 话题 | 类型和内容 |
| --- | --- | --- |
| USB | `/camera/usb/color/image_raw/compressed` | `sensor_msgs/msg/CompressedImage`，JPEG 彩色图 |
| USB | `/camera/usb/color/camera_info` | `sensor_msgs/msg/CameraInfo`，图像尺寸；未标定，`K[0] = 0` |
| RealSense | `/camera/rs/color/image_raw/compressed` | `sensor_msgs/msg/CompressedImage`，JPEG 彩色图 |
| RealSense | `/camera/rs/color/camera_info` | 彩色相机内参 |
| RealSense | `/camera/rs/depth/image_raw/compressed` | `sensor_msgs/msg/CompressedImage`，16 位单通道 PNG 深度图 |
| RealSense | `/camera/rs/depth/camera_info` | 深度相机内参 |

彩色图从 BGR 数据编码为 JPEG，`format` 为 `bgr8; jpeg compressed bgr8`。JPEG 有损，`jpeg_quality` 默认 80，范围 1～100；值越大通常质量越高、数据也越大。

深度图按设备的深度比例转换为整数毫米再编码为 PNG，`format` 为 `16UC1; png compressed`。PNG 无损保留转换后的整数：`0` 为无效值，`1`～`65535` 分别表示 0.001～65.535 米。换算会四舍五入到毫米，小于 1 毫米的有效值保留为 1；舍入后超出 65.535 米表示范围的值记为无效。**PNG 无损不表示毫米换算前的亚毫米精度也被保留。** `png_compression` 默认为 3，范围 0～9；增大压缩级别通常会增加编码耗时。

深度话题使用普通 PNG 格式的 `CompressedImage`，不是 `compressedDepth` 插件的带专用头格式。下面的 Python 示例可直接解码两种消息：

```python
import cv2
import numpy as np

# msg 是对应话题的 sensor_msgs/msg/CompressedImage
encoded = np.frombuffer(msg.data, dtype=np.uint8)
image = cv2.imdecode(encoded, cv2.IMREAD_UNCHANGED)
# 彩色：uint8 的 BGR 图；深度：uint16，单位毫米，0 为无效值
```

资源节点不发布未压缩图像。RealSense 色彩图和深度图各在自己的光学坐标系中，**没有做深度对齐**。标定来自 RealSense 当前流；支持将 Brown-Conrady 和无畸变表示为 `plumb_bob`，Kannala-Brandt4 表示为 `equidistant`。其他畸变模型不会被错误转换：相机信息仍提供内参，但畸变模型及系数为空。

图像和对应的 CameraInfo 使用同一时间戳。时间戳取资源节点读取帧时的 ROS 时钟，并非硬件曝光时刻；同一 RealSense frameset 的彩色图和深度图使用相同的读取时间戳。两个相机之间以及相机和机械臂/触觉之间没有硬件同步，采集器需要自行根据时间戳关联，并考虑传输延迟。`frame_id` 是配置的字符串；RealSense 色彩图和深度图分别添加 `_color`、`_depth` 后缀，节点不会发布 TF 或相机之间的外参。

话题采用 ROS 传感器数据 QoS（best effort）。订阅者应使用兼容的 QoS，例如 `rclpy.qos.qos_profile_sensor_data`，否则可能发现话题却收不到图像。可以先用以下命令检查：

```bash
ros2 topic list
ros2 topic hz /camera/usb/color/image_raw/compressed
ros2 topic hz /camera/rs/depth/image_raw/compressed
ros2 topic bw /camera/usb/color/image_raw/compressed
ros2 topic bw /camera/rs/color/image_raw/compressed
ros2 topic bw /camera/rs/depth/image_raw/compressed
ros2 topic echo --once /camera/rs/depth/camera_info --qos-reliability best_effort
```

压缩后的实际带宽取决于画面内容、质量、PNG 压缩级别和实际帧率，需测量三路话题的带宽并相加；压缩也会占用 CPU。当前 `assembly_data_collector` 尚未订阅或保存图像，资源节点负责发布，采集器后续可直接保存压缩数据并按时间戳关联任务数据。

#### 在 RViz2 中查看彩色图

RViz2 所在机器需要安装压缩图像的订阅插件。ROS 2 Humble 可执行：

```bash
sudo apt install ros-humble-compressed-image-transport
source /opt/ros/humble/setup.bash
ros2 pkg prefix compressed_image_transport
```

安装后重启 RViz2，通过 `Add` → `By display type` 添加 `Image` 显示。展开左侧 `Image`，双击 `Topic` 右侧的值，手动输入完整的压缩话题，例如 `/camera/usb/color/image_raw/compressed`，按回车；再展开 `Topic`，将 `Reliability Policy` 设为 `Best Effort`。Humble 的话题下拉列表按 `sensor_msgs/msg/Image` 类型筛选，而这里仅发布 `CompressedImage`，因此压缩话题可能不会列出；手动输入完整话题后由 image_transport 的 compressed 插件订阅。插件应安装在运行 RViz2 的机器上，不一定是发布相机的机器。

如果报 `image_transport/compressed_sub` 不存在，而插件列表只有 `image_transport/raw_sub`，检查插件是否已在 RViz2 所在环境安装，并在加载 ROS 环境后重新启动 RViz2。

USB 的 `fps` 是向设备请求的帧率，不保证实际达到该值。可用 `v4l2-ctl --device=/dev/videoN --list-formats-ext` 查看相机各分辨率和像素格式支持的帧率；当前节点还要顺序读取帧、编码 JPEG 并发布，读取和编码耗时、USB 总线以及订阅端丢帧都可能影响 `ros2 topic hz` 的测量值。可以分别检查设备支持的模式和 CPU 负载，再按需调整分辨率、帧率或 JPEG 质量。

---

## 三、其他设备控制

### 3.1 EU 电机控制

直接采用 RUIO 提供好的包，这里并未做封装。接收端是否由 `resources.launch.py` 启动由配置中的 `defaults.eu_motor` 控制，业务侧只需要往 `/eu_can/command` 发 JSON。

位置编号与脉冲的对应关系写在：

```text
src/eu_can_ros2/config/motor_positions.ini
```

当前 `[positions]` 映射（1000 pulse = 1°）：

| 编号 | 脉冲 | 角度 |
|------|------|------|
| `0` | `0` | 0° |
| `1` | `180000` | 180° |
| `2` | `-180000` | -180° |
| `3` | `90000` | 90° |
| `4` | `-90000` | -90° |

接收端只在启动时读取 INI。改完配置后必须重启 `eu_can_receiver`（或重新 launch `resources.launch.py`），只改文件不会生效。

#### 3.1.1 `/eu_can/command` 电机控制接口

**说明**：按 INI 预设编号控制电机到达绝对位置。`position` 是编号，不是脉冲。

**示例**：

```bash
# 0°
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control\",\"position\":0}'"
# 180°
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control\",\"position\":1}'"
# -180°
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control\",\"position\":2}'"
# 90°
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control\",\"position\":3}'"
# -90°
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control\",\"position\":4}'"
```

不查预设表、直接下发脉冲时用 `control_pulse`：

```bash
ros2 topic pub --once /eu_can/command std_msgs/msg/String \
  "data: '{\"command\":\"control_pulse\",\"pulse\":45000}'"
```

到位可订阅 `/eu_can/status`，关注 `target_position_key`、`target_position` 和 `position_reached`。

---

## 四、接口数据结构

### Execute.srv

```
string command
string[] param_keys
string[] param_values
---
bool success
string message
string[] result_keys
string[] result_values
int32 error_code
```

### State.srv

```
string type
---
bool success
string message
string[] state_keys
string[] state_values
```

### Execute.action

```
string command
string[] param_keys
string[] param_values
---
string status
float32 progress
string[] feedback_keys
string[] feedback_values
---
bool success
string message
string[] result_keys
string[] result_values
int32 error_code
```

### Sensor.msg

```
string sensor_type
int32  sensor_index
string data_json
```

---

## 五、启动方式

### 统一资源配置

`config/default.yaml` 同时管理机械臂、EU 电机和传感器。所有设备节点都在同一文件中通过 `enabled` 或选择项控制：

```yaml
defaults:
  arms: left
  eu_motor: 0

sensors:
  default: none
  profiles:
    mx:
      type: mx
      namespace: sensor
      publish_hz: 50.0
      parameters:
        ports: ['/dev/ttyUSB0', '/dev/ttyUSB1']
```

每次启动只创建一个传感器节点。把 `sensors.default` 改为 `mx` 或 `tashan` 即可选择本次启动的传感器；`none` 表示不启动。`profiles` 下可以增加任意命名的配置项，选中的 profile 名称就是 ROS 节点名，`parameters` 会原样作为传感器节点参数。当前支持 `mx` 和 `tashan`。

EU 电机固定使用 `eu_can_ros2` 包内的 `motor_positions.ini`。`defaults.eu_motor: 1` 启动，`0` 关闭。

每侧机械臂保存多个类型 profile，切换时只需要改 `default`，不需要逐项修改 IP 和末端参数：

```yaml
arm_l:
  default: realman
  profiles:
    rokae:
      robot_ip: 192.168.2.160
      end_effector: portable_suction
      suction_port: /dev/ttyUSB0
      toolset: { ... }
    realman:
      robot_ip: 192.168.10.18
      robot_port: 8080
      end_effector: ir_eg2
```

`arm_l`、`arm_r` 各自拥有独立的 `default` 和 `profiles`，两侧可以自由组合。末端按具体型号选择：`dh_pgea` 用于 Rokae 并配置 `slave_addr`；`ir_eg2` 用于 Realman 的因时夹爪且不需要从站地址；`suction` / `portable_suction` 配置 `suction_port`；`none` 不需要末端字段。Rokae 的 `toolset` 不会传给 Realman profile。

如果 profile 中省略 `end_effector`，系统按 `none` 处理，不会连接任何末端，也不会要求 `slave_addr` 或 `suction_port`。如果写明 `dh_pgea` 却缺少 `slave_addr`，或写明吸盘却缺少 `suction_port`，启动会直接报错，不会用默认地址误连接设备。`dh_pgea` 和 `ir_eg2` 也会校验是否对应 Rokae / Realman 机械臂。

```bash
ros2 launch assembly_resources resources.launch.py
```

当前配置启动左臂 Realman（`192.168.1.18`）和已启用的相机，不启动 EU 电机和触觉传感器。只启动其他机械臂组合时使用 `arms:=left` 或 `arms:=right`；未选中的一侧不会创建节点，也不会尝试连接：

```bash
ros2 launch assembly_resources resources.launch.py arms:=left
ros2 launch assembly_resources resources.launch.py arms:=right
ros2 launch assembly_resources resources.launch.py arms:=none  # 不启动机械臂
```

需要恢复双臂时显式传入 `arms:=both`，也可以修改配置文件中的 `defaults.arms` 永久改变默认值。

不需要修改文件时，可以在本次启动临时覆盖侧别类型：

```bash
ros2 launch assembly_resources resources.launch.py arm_l_type:=rokae
```

EU 电机可以在本次启动中独立覆盖：

```bash
ros2 launch assembly_resources resources.launch.py eu_motor:=1
```

也可以使用另一份 profile 配置文件：

```bash
ros2 launch assembly_resources resources.launch.py config:=/path/to/default.yaml
```

左、右臂的服务名分别保持 `/arm_l/l/execute`、`/arm_r/r/execute`。Realman 当前支持基础运动接口 `move_absj`、`move_j`、`move_l`、`move_c`、`move_l_offset_xyz` 和 `move_l_offset_pose`，七轴机型还支持 `move_absj_offset`。旧名 `move_offset` 和 `move_offset_2` 分别兼容对应的直线增量命令。`move_absj` 的关节角统一使用弧度，内部按控制器实际轴数校验并转换为 Realman SDK 要求的角度后调用 `rm_movej`；`move_j`、`move_l`、`move_c` 的位姿使用米和弧度。`move_j` 支持单点或批量位姿，批量时依次执行；`move_l` 和 `move_c` 每次只接受一个运动段。`move_l_offset_xyz` 接收 `[dx,dy,dz]`（米），基于当前位置沿工作坐标系做直线平移并保持姿态不变。四代控制器使用 `rm_movel_offset`；三代及以下控制器自动读取当前位姿后通过 `rm_movel` 完成同样的平移。`move_l_offset_pose` 接收 `[dx,dy,dz,drx,dry,drz]`，位置单位为米、姿态增量单位为度，读取当前位姿并按分量相加后调用 `rm_movel`。`zone` 为 0–100 的整数百分比。Realman 因时夹爪由 `eef/ir_eg2.py` 中的 `IREG2Gripper` 封装，通过机械臂 SDK 控制。

`ArmResourceNode` 只传递项目的统一 `speed`，Realman 调速规则封装在 `RealmanRobot` 内部。程序速度输入范围为 `0~1000`，适配器线性映射到 SDK 的 `1~100%`：

```text
SDK 速度百分比 = speed / 1000 × 100
```

例如 `speed=100` 对应 `10%`，`speed=200` 对应 `20%`，`speed=500` 对应 `50%`，`speed=1000` 对应 `100%`。`speed=0` 为保证运动接口有效会限制为 `1%`。省略 `speed` 时，Realman 使用安全默认值 `50`，对应 `5%`；省略 `zone` 时默认为 `0`。Realman 的 `zone` 在显式传入时直接使用 0–100 的整数百分比。

Realman 当前不会应用 launch 中的 Rokae `toolset`，使用前需检查控制器自身的工具坐标系。力控接口尚未接入；软件急停可用于程序控制，但实机测试仍必须保留独立硬件急停。

Realman 的 `get_state` 当前支持 `joints`、`cartesian`、`robot_status`、`get_toolset`，以及配置了具体末端后的 EEF/夹爪状态。`wrench` 需要实际六维力传感器，当前未接入；无传感器时会明确返回暂未实现。

### Launch 文件启动（推荐）

```bash
ros2 launch assembly_resources resources.launch.py
```

### 单独启动传感器

```bash
# 触觉传感器节点
ros2 run assembly_resources sensor_resource_node \
  --ros-args -r __ns:=/sensor
```

---

## 六、构建

```bash
cd car_key_assembly_ws

# 1. 先构建接口包
colcon build --packages-select assembly_interfaces

# 2. 再构建资源包
colcon build --packages-select assembly_resources --symlink-install
```

---

## 安全提示

1. **命名**：关节控制接口为 `move_absj`，笛卡尔空间控制接口为 `move_j`（与珞石官方一致）
2. **批量**：`move_absj` 和 `move_j` 支持多个点同时传入，`move_absj_offset`、`move_l_offset_xyz` 和 `move_l_offset_pose` 不支持
3. **速度**：默认 `speed=200`、`speed_ratio=0.2`，实际速度 = speed × speed_ratio。协作臂有效范围 `5 ~ 4000` mm/s。**调整时只改一个，不要两个同时改！**
4. **转弯区**：运动命令可单独传 `zone`，有效范围 `0 ~ 200`；`< 1` 为 fine 停止点。
5. **姿态单位**：`move_l_offset_pose`（兼容名 `move_offset_2`）的姿态增量单位是**度**，其余笛卡尔位姿单位是**弧度**
6. **末端**：`eef_open` / `eef_close` 为通用接口，根据 `end_effector` 的型号选择 `dh_pgea`、`ir_eg2` 或吸盘驱动
