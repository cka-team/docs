# Car_Key_Assembly

资源节点的 ROS 接口见 [接口文档](gateway/ros.md)，局域网 HTTP 调用见 [FastAPI 调用文档](gateway/fastapi.md)。

## quick start

1. clone 仓库

```
cd /your-path
git clone git@github.com:cka-team/car_key_assembly_ws.git
cd car_key_assembly_ws

# 拉取子模块
git submodule update --init --recursive
```

注：`your-path` 是你自己的路径

2. 安装驱动

- rokae 驱动安装 

**rokae_sdk sdk 包路径配置**

```
vim ~/.bashrc

# 写入
export PYTHONPATH=$PYTHONPATH:/your-path/car_key_assembly_ws/src
```

- realman 驱动安装

直接安装官方 python 开发包

```
pip install Robotic_Arm
```

- tashan 传感器

详细阅读 `CH31PAR_LINUX` 文件夹中 README 文件

3. 编译 interfaces 包

```
cd /your-path/car_key_assembly_ws
colcon build --packages-select assembly_interfaces
```

测试
```
ros2 interface show assembly_interfaces/srv/State
```

4. 编译 resources 包 

```
colcon build --packages-select assembly_resources --symlink-install

# 详细教程看 eu_can_ros2 包
colcon build --packages-select eu_can_ros2 --symlink-install
```

5. 配置启动参数

机械臂启动参数说明

| param | 默认值 | 说明 |
|------|-----------|------|
| `robot_ip`     | `192.168.2.160` | 机械臂 IP, 左臂 `.160`, 右臂 `.161`  |
| `end_effector` | `gripper` | 末端执行器类型：`gripper`、`suction` 或 `portable_suction` |
| `slave_addr`   | `1` | 夹爪 Modbus 从站地址, 用以区分两个夹爪，1 为 tashan, 2 为mx |
| `suction_port` | `/dev/ttyUSB0` | 吸盘串口设备路径 |

传感器启动配置参数

| param | 默认值 | 说明 |
|------|-----------|------|
| `sensor_type` | `tashan` | 传感器类型 `mx` 或者 `tashan` |
| `ports` | `['2,0x36', '2,0x6d', '3,0x36', '3,0x6d']` | 串口列表, tashan 和 mx 传值不同，mx 传值`['/dev/ttyUSB0', '/dev/ttyUSB1', '/dev/ttyUSB2', '/dev/ttyUSB3',]` |
| `publish_hz`   | `50` | topic 发布频率 |

测试接口
```
# 窗口1
ros2 launch assembly_resources resources.launch.py

# 窗口2 任选一挑执行
ros2 service call /arm_l/l/get_state assembly_interfaces/srv/State "{type: 'robot_status'}"
ros2 service call /arm_l/l/get_state assembly_interfaces/srv/State "{type: 'gripper_status'}"
```

~~6. 启动坐标系关系节点~~

```
ros2 launch assembly_resources frames.launch.py
```

## package

```
car_key_assembly_ws/
├── log/
└── src/
    ├── assembly_interfaces/          # 自定义 ROS 2 接口（不变）
    │
    ├── assembly_resources/           # 资源节点包（Python）
    │   ├── assembly_resources/
    │   │   ├── __init__.py
    │   │   ├── arm_node.py           # 机械臂资源节点（封装珞石SDK）
    │   │   ├── camera_node.py        # 相机资源节点
    │   │   ├── gripper_node.py       # 气爪/IO资源节点
    │   │   └── utils.py              # 通用功能
    │   └── launch/
    │
    └── assembly_process/             # 工序 + 编排 + 资源客户端
        ├── assembly_process/
        │   ├── __init__.py
        │   ├── step_base.py          # 工序基类
        │   ├── steps/                # 具体工序实现
        │   │   ├── __init__.py
        │   │   ├── home.py
        │   │   ├── force_assembly.py
        │   │   └── visual_locate.py
        │   ├── orchestrator.py       # 编排器（主逻辑）
        │   └── main.py               # 入口：启动编排器
        └── launch/
```

## 架构

```
┌───────────────────────────────────────────────────┐
│          编排层 (Orchestrator)                     │
│  - 加载工序配方                                   │
│  - 顺序调用工序 execute()                         │
│  - 处理失败 (重试/报警)                           │
└─────────────────┬─────────────────────────────────┘
                  │ 调用工序对象
┌─────────────────▼─────────────────────────────────┐
│             工序层 (Process Steps)                 │
│  - 每个工序实现统一接口                           │
│  - execute() 中: 申请资源 -> 业务逻辑 -> 释放资源   │
│  - 不直接操作硬件，只通过通信层调用资源接口         │
└─────────────────┬─────────────────────────────────┘
                  │ 通过 ROS 2 客户端调用
┌─────────────────▼─────────────────────────────────┐
│         通信中间件层 (ROS 2)                       │
│  - Service, Action, Topic                         │
│  - 仅作数据通路，不包含业务逻辑                    │
└──┬─────────┬─────────┬─────────┬─────────────────┘
   │         │         │         │
┌──▼───┐ ┌──▼───┐ ┌───▼──┐ ┌───▼──────┐
│Arm A │ │Arm B │ │Camera│ │ForceSensor│
│资源  │ │资源  │ │资源  │ │资源      │
│节点  │ │节点  │ │节点  │ │节点      │
└──────┘ └──────┘ └──────┘ └──────────┘
 (SDK直控) (SDK直控)  (驱动)    (驱动)
```

## node

资源节点，是指所有可以共享的资源，比如机械臂、相机、传感器、夹爪

## step 

操作工序，是指每个子任务的完整步骤，例如上料，包括来料、取料、放料完整步骤

## 多机通信

```
vim ~/.bashrc

export ROS_DOMAIN_ID=7
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export ROS_LOCALHOST_ONLY=0
```

## faq

### action 和 srv 怎么选

- 倾向于**同步**操作选 srv
- 倾向于**异步**操作选 action

### 左右臂区分

左臂 IP 192.168.2.160

右臂 IP 192.168.2.161

### tashan 传感器无法识别

大概率 ch341 驱动掉了

```bash
# 查看是否存在 ID 1a86:5512 QinHeng Electronics CH341 in EPP/MEM/I2C mode, EPP/I2C adapter 字样
lsusb

# 查看是否存在 ch34x_pis.ko 驱动
ls /dev/ch*

cd /path/to/CH341PAR_LINUX/driver

# 安装驱动
sudo make install
```

### 话题残留问题

程序全部退出，仍然有残留话题存在

```bash
humble@humble-M9:~/code/car_key_assembly_ws$ ros2 topic list
/parameter_events
/rosout
/sensor/tashan/sensor_data
```

1. 首先保证所有设备 `ROS_DOMIN_ID` 相同

2. 如果节点因为崩溃或者被 `kill -9` 后发现节点残留, 执行

```
ros2 daemon stop
sudo rm -rf /dev/shm/*dds* 2>/dev/null
rm -rf ~/.ros/*
ros2 daemon start
```
