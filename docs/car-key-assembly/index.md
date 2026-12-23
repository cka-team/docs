# Car Key Assembly

汽车钥匙组装 ROS 2 工作空间，提供机械臂、末端执行器、传感器、相机和 EU 电机接口，以及 HTTP 网关和数据采集工具。

## 安装与编译

以下以 Ubuntu 22.04、ROS 2 Humble 为例，先安装 ROS、colcon 和 rosdep：

```bash
git clone --recursive git@github.com:cka-team/car_key_assembly_ws.git
cd car_key_assembly_ws
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -r -y
```

编译全部包：

```bash
colcon build --symlink-install
source install/setup.bash
```

编译指定包（例如 EU 电机包）：

```bash
colcon build --symlink-install --packages-select eu_can_ros2
source install/setup.bash
```

编译多个指定包时，在 `--packages-select` 后依次填写包名；这些包的工作空间依赖需要先编译。

如果克隆时没有下载子模块，先执行 `git submodule update --init --recursive`。EU 电机的厂商库仅支持 Linux x86_64；CAN 权限及其他依赖见 [EU 电机文档](src/eu_can_ros2/README.md)。其他设备按需安装对应 SDK 或驱动：Realman 的 `Robotic_Arm`、串口设备的 `pyserial`、RealSense 的 `pyrealsense2`，以及 [Tashan 驱动](src/sdk/CH341PAR_LINUX/README.md)。使用 Rokae 时需匹配 Python 版本和架构的 SDK，并执行：

```bash
export PYTHONPATH="$PWD/src${PYTHONPATH:+:$PYTHONPATH}"
```

## 配置与启动

首次启动时，程序会将 [配置模板](src/assembly_resources/config/default.yaml) 复制到项目根目录的 `.config/assembly_resources.yaml`。在该文件中设置设备地址，并选择需要启动的设备，例如：

如需在首次启动前配置设备，可先在项目根目录执行：

```bash
mkdir -p .config && cp -n src/assembly_resources/config/default.yaml .config/assembly_resources.yaml
```

```yaml
defaults:
  arms: [arm_l]        # 启动左臂
  cameras: [usb, rs]   # 启动两个相机
  sensors: []          # 不启动传感器
  eu_motor: 0          # 0 关闭，1 启动

arms:
  arm_l: realman_1     # 左臂使用的设备名称
  arm_r: rokae_1       # 右臂使用的设备名称
```

rs 序列号可通过以下代码查询
```bash
python3 -c "import pyrealsense2 as rs; ctx = rs.context(); [print(d.get_info(rs.camera_info.serial
_number)) for d in ctx.query_devices()]"
```

在工作空间根目录使用 `bash ./start.sh` 启动，或通过 `config:=/绝对路径/config.yaml` 指定其他配置文件。启动前确认设备连接和现场状态：EU 电机默认连接后自动使能并松开抱闸，吸盘也可能在启动后动作。

## gateway 使用

如果想启动 fastapi 接口，在另一个已加载 ROS 和工作空间环境的终端启动 HTTP 网关：

```bash
ros2 run assembly_gateway gateway
```

访问 `http://127.0.0.1:8000/docs` 查看接口。网关默认监听 `0.0.0.0:8000` 且没有内置认证，请限制端口的网络访问。

## faq

- webrtc 推流画面 firefox 加载失败

  1. 在 Firefox 地址栏打开 about:config。
  2. 搜索 media.peerconnection.ice.obfuscate_host_addresses。
  3. 如果当前值为 true，暂时改为 false。
  4. 刷新相机网页，查看两个画面是否出现。

- [ROS 接口](gateway/ros.md)
- [HTTP 接口](gateway/fastapi.md)
- [数据采集](src/assembly_data_collector/README.md)
- [EU 电机](src/eu_can_ros2/README.md)
- [更新记录](changelog.md)
