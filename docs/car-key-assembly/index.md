# Car Key Assembly

Car Key Assembly 是面向汽车钥匙组装场景的 ROS 2 工作空间。项目将 Rokae、Realman 机械臂及其末端执行器、触觉传感器、USB/RealSense 相机和 EU 电机封装为 ROS 服务、Action 和话题，并提供可从其他主机调用的 HTTP 网关和数据采集工具。实际可用资源取决于连接的设备和配置。

设备接口及参数见 [ROS 接口文档](gateway/ros.md)，HTTP 调用见 [FastAPI 接口文档](gateway/fastapi.md)，项目变化见 [Changelog](changelog.md)。

## 环境与构建

以 Ubuntu 22.04、ROS 2 Humble 为例，安装 ROS、colcon 和 rosdep 后获取代码：

```bash
git clone --recursive git@github.com:cka-team/car_key_assembly_ws.git
cd car_key_assembly_ws
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y
```

如果已克隆但缺少 `assembly_interfaces`，执行 `git submodule update --init --recursive`。按需要使用的设备安装其依赖：

| 资源 | 额外依赖或准备 |
| --- | --- |
| Rokae 机械臂 | SDK 位于 `src/sdk/rokae_sdk/Release/linux`，需使用与 Python 版本和机器架构匹配的动态库，并将工作空间的 `src` 加入 `PYTHONPATH`。 |
| Realman 机械臂 | 安装厂商 Python SDK `Robotic_Arm`。 |
| 吸盘、MX 触觉传感器 | 安装 `pyserial`，并确认串口设备路径及访问权限。 |
| Tashan 触觉传感器 | 按 `src/sdk/CH341PAR_LINUX/README.md` 中的说明安装驱动。 |
| RealSense 相机 | 安装 `pyrealsense2` 并确认设备可访问。 |
| HTTP 网关 | 安装 `fastapi`、`uvicorn`、`wsproto`。 |
| EU 电机 | 需要 CAN 设备和厂商库依赖；构建及 CAN 配置见 `src/eu_can_ros2/README.md`。 |

例如使用 Rokae 和 HTTP 网关时：

```bash
export PYTHONPATH="$PWD/src${PYTHONPATH:+:$PYTHONPATH}"
python3 -m pip install fastapi uvicorn wsproto
```

编译资源节点、网关及其 ROS 依赖：

```bash
colcon build --symlink-install --packages-up-to assembly_resources assembly_gateway
source install/setup.bash
```

启用 EU 电机时还需编译该包：`colcon build --symlink-install --packages-select eu_can_ros2`，之后重新执行 `source install/setup.bash`。新终端也需先 source ROS 和工作空间环境；使用 Rokae 的终端还需设置上述 `PYTHONPATH`。

## 配置与启动

按现场设备修改 `src/assembly_resources/config/default.yaml`：

- `defaults.arms` 选择 `left`、`right`、`both` 或 `none`；`defaults.eu_motor` 使用 `1` 启用电机、`0` 关闭。
- `arm_l`、`arm_r` 的 `default` 选择 `profiles` 中的机械臂类型，并设置对应的 `robot_ip`、末端和工具坐标系。`dh_pgea` 只支持 Rokae，需设置 `slave_addr`；`ir_eg2` 只支持 Realman；`suction` 和 `portable_suction` 需设置 `suction_port`；`none` 不创建末端。
- `sensors.default` 选择 `none` 或已配置的传感器 profile，检查对应的设备地址和发布频率。
- 在 `cameras` 中为需要的相机设置 `enabled`、设备路径或 RealSense 序列号、分辨率和帧率。

以下命令明确使用源码目录中的配置，修改 YAML 后无需依赖已安装配置副本是否更新：

```bash
ros2 launch assembly_resources resources.launch.py \
  config:="$PWD/src/assembly_resources/config/default.yaml"
```

启动时可追加 `arms:=left`、`arm_l_type:=rokae`、`arm_r_type:=realman`、`eu_motor:=0` 或 `usb_device:=/dev/video0` 覆盖对应配置。`usb_device` 只覆盖名称为 `usb` 且已启用的 USB 相机。

吸盘的 `eef_close_on_startup` 默认为 `true`，节点启动约 2 秒后会执行关闭：`suction` 暂停吸气，`portable_suction` 打开放气阀；夹爪不会因此自动闭合。启动和运动前请确认设备连接、工作空间及现场状态。

## 简单使用

在另一个已加载环境的终端，查询已启动左臂的状态：

```bash
ros2 service call /arm_l/l/get_state assembly_interfaces/srv/State \
  "{type: 'robot_status'}"
```

按配置选择 `/arm_l/l` 或 `/arm_r/r`，并检查响应的 `success` 和 `message`。其他命令、状态类型和话题见 [ROS 接口文档](gateway/ros.md)。

需要通过 HTTP 访问时，在同一 ROS 域的终端启动网关：

```bash
ros2 run assembly_gateway gateway
curl http://127.0.0.1:8000/health
```

网关默认监听 `0.0.0.0:8000`，没有内置认证；应限制可访问该端口的网络，也可通过 `--host` 和 `--port` 修改监听地址。打开 `http://127.0.0.1:8000/docs` 可查看交互式接口，具体请求格式见 [FastAPI 接口文档](gateway/fastapi.md)。
