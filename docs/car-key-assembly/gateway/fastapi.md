# assembly_gateway — FastAPI 调用文档

网关运行在安装 ROS 2 和资源节点的控制主机上；训练主机通过 HTTP 访问，无需安装 ROS 或编译接口包。设备命令、字段和单位以 [ROS 接口文档](ros.md)为准。

以下示例中的 `192.168.1.10` 是控制主机 IP，话题和服务名称应按实际配置替换。

## 一、启动

在控制主机编译并启动资源节点：

```bash
python3 -m pip install fastapi uvicorn wsproto
source /opt/ros/humble/setup.bash
colcon build --packages-up-to assembly_gateway assembly_resources
source install/setup.bash
ros2 launch assembly_resources resources.launch.py
```

在另一个终端启动网关：

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 run assembly_gateway gateway
```

资源节点和网关需要处于同一个 ROS 域。网关默认监听 `0.0.0.0:8000`，可通过 `--host` 和 `--port` 修改；局域网中能访问该端口的主机均可调用，无需认证。`/docs` 提供交互式接口文档。

## 二、接口分类

| 场景 | HTTP 接口 | 访问方式 |
| --- | --- | --- |
| 调用 ROS Service | `POST /service` | 一次请求，返回 ROS 响应 |
| 接收 Topic 消息 | `POST /v1/topics/read` | 一次读取，返回完整消息 JSON |
| 接收 Topic 字节数据，如图像 | `POST /v1/topics/read/binary` | 一次读取，返回指定字段的原始字节 |
| 接收 Topic 消息 | `POST /v1/topics/stream` | SSE 长连接，持续接收新消息 |
| 发布 Topic 消息 | `POST /v1/topics/publish` | 一次发布 |
| 发布 Topic 消息 | `WS /v1/topics/publish/stream` | WebSocket 长连接，持续发布 |
| 提交 Action | `POST /v1/actions/send_goal` | 一次提交 |
| 查询 Action 状态和反馈 | `GET /v1/actions/{id}` | 一次查询 |
| 取消 Action | `POST /v1/actions/{id}/cancel` | 一次提交取消请求 |
| 检查网关 HTTP 进程 | `GET /health` | 一次查询，不代表设备在线 |

接收 Topic 可选择单次读取或 SSE；发布 Topic 可选择单次请求或 WebSocket。有请求体的接口使用 JSON，单次 HTTP 请求可直接传入 Python 字典：`requests.post(..., json=字典)`。

## 三、接收 Topic

### 3.1 通用参数

| 字段 | 适用接口 | 说明 |
| --- | --- | --- |
| `topic` | 所有接收接口 | 必填，ROS 话题完整名称 |
| `message_type` | 所有接收接口 | 必填，例如 `assembly_interfaces/msg/Observation`；类型需安装在控制主机 |
| `qos` | 所有接收接口 | `sensor_data`（默认）或 `reliable`，需与发布端兼容 |
| `timeout` | 单次读取 | 最长等待秒数，默认 10，必须大于 0 |
| `max_age` | 单次读取 | 可选，限制网关缓存年龄，单位秒；不填可能返回已有旧缓存 |
| `field` | 单次二进制读取 | 顶层字节数组字段，默认 `data` |
| `binary_field` | SSE | 可选的顶层字节数组字段，如 `data`；以 Base64 放入 JSON |

### 3.2 单次读取

以右臂观测为例：

```bash
curl -X POST 'http://192.168.1.10:8000/v1/topics/read' \
  -H 'Content-Type: application/json' \
  -d '{"topic":"/arm_r/r/observation",
       "message_type":"assembly_interfaces/msg/Observation",
       "qos":"reliable","timeout":5,"max_age":0.5}'
```

返回 JSON 的 `message` 保留 ROS 消息字段，`gateway.received_unix` 是网关收到消息的 Unix 时间，`gateway.age_ms` 是返回时的缓存年龄。首次读取会等待消息；在 `timeout` 内没有符合 `max_age` 条件的消息时返回 503。

### 3.3 SSE 长连接

使用相同的 `topic`、`message_type` 和 `qos` 参数，发送到 `POST /v1/topics/stream`；单次读取的 `timeout` 和 `max_age` 不适用于 SSE。训练主机可先用 `pip install requests` 安装依赖，再直接接收：

```python
import json
import time
import requests

url = 'http://192.168.1.10:8000/v1/topics/stream'
payload = {
    'topic': '/arm_r/r/observation',
    'message_type': 'assembly_interfaces/msg/Observation',
    'qos': 'reliable',
}

while True:
    try:
        with requests.post(url, json=payload, stream=True, timeout=(3, 35)) as response:
            response.raise_for_status()
            for line in response.iter_lines(chunk_size=None, decode_unicode=True):
                if line.startswith('data: '):
                    event = json.loads(line[6:])
                    print(event['message'], event['gateway']['sequence'])
    except requests.HTTPError as exc:
        if exc.response is not None and 400 <= exc.response.status_code < 500:
            raise  # 请求参数有误，应先修正
        print(f'网关错误：{exc}')
    except requests.RequestException as exc:
        print(f'连接中断：{exc}')
    time.sleep(1)
```

每条消息格式为 `data: {JSON}\n\n`，JSON 包含 `message` 和 `gateway`。除接收时间和缓存年龄外，`gateway.sequence` 是该网关 ROS 订阅收到消息的递增序号；订阅重建后从头计数。

一个连接接收一个 Topic，只推送连接建立后的新消息。无新消息时每 15 秒发送注释心跳；心跳不表示设备仍在发布。断线后需重新连接，不会补发断线期间的消息。客户端跟不上时网关会保留尚未发送的最新消息，因此不保证逐帧或逐事件送达。客户端应自行判断观测是否超时；`age_ms` 不包含之后的网络和客户端缓冲时间。若经过反向代理，需关闭响应缓冲。此接口使用 POST，浏览器原生 `EventSource` 无法直接发送请求体，可使用流式 `fetch`。

### 3.4 常用 Topic

下表每个话题都支持上述**单次读取和 SSE 长连接**。将示例请求中的 `topic`、`message_type` 和 `qos` 替换为对应值即可。

| 数据 | `topic` | `message_type` | `qos` |
| --- | --- | --- | --- |
| 机械臂观测 | `/arm_r/r/observation` 或 `/arm_l/l/observation` | `assembly_interfaces/msg/Observation` | `reliable` |
| 触觉传感器 | `/sensor/tashan/sensor_data` | `assembly_interfaces/msg/Sensor` | `reliable` |
| 电机状态 | `/eu_can/status` | `std_msgs/msg/String` | `reliable` |
| USB 彩色图像 | `/camera/usb/color/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `sensor_data` |
| USB 相机信息 | `/camera/usb/color/camera_info` | `sensor_msgs/msg/CameraInfo` | `sensor_data` |
| RealSense 彩色图像 | `/camera/rs/color/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `sensor_data` |
| RealSense 彩色相机信息 | `/camera/rs/color/camera_info` | `sensor_msgs/msg/CameraInfo` | `sensor_data` |
| RealSense 深度图像 | `/camera/rs/depth/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `sensor_data` |
| RealSense 深度相机信息 | `/camera/rs/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | `sensor_data` |

触觉消息的 `message.data_json` 和电机状态的 `message.data` 本身是 JSON **字符串**，需要再次解析。电机状态包含事件和遥测；单次读取及上述 SSE 都可能跳过中间事件，不能用来保证完整事件记录。

### 3.5 相机图像

单次读取原始图像字节：

```python
import requests

camera = {
    'topic': '/camera/usb/color/image_raw/compressed',
    'message_type': 'sensor_msgs/msg/CompressedImage',
    'timeout': 5,
    'max_age': 0.5,
}
response = requests.post(
    'http://192.168.1.10:8000/v1/topics/read/binary', json=camera, timeout=10)
response.raise_for_status()
image_bytes = response.content  # JPEG；深度图为 PNG
```

该接口默认只返回 `data` 字段，不含 ROS `header` 或 `format`；响应头 `X-Gateway-Age-Ms` 和 `X-Gateway-Received-Unix` 提供网关接收信息。需要完整消息时可用普通 `/v1/topics/read`，其中 `message.data` 是整数数组。

持续接收图像时，将 3.3 节的 SSE `payload` 换成相机话题和类型，并增加 `'binary_field': 'data'`。在接收循环中解码：

```python
import base64

image_bytes = base64.b64decode(event['message']['data'])
stamp = event['message']['header']['stamp']
```

SSE 保留 `header`、`format` 等字段；Base64 会使图像数据量增加约三分之一。相机分辨率、格式及深度单位见 [ROS 相机文档](ros.md#23-相机资源节点)。

## 四、Service

所有 ROS Service 统一调用 `POST /service`，在 JSON 中填写 ROS 服务名和原请求字段：

```bash
curl -X POST 'http://192.168.1.10:8000/service' \
  -H 'Content-Type: application/json' \
  -d '{"service":"/sensor/tashan/get_state","request":{"type":"sensor_status"}}'
```

例如机械臂命令使用 `/arm_r/r/execute`，状态查询使用 `/arm_r/r/get_state`，停止使用独立的 `/arm_r/r/stop`。`request` 必须是对象，没有字段时填 `{}`；网关自动发现服务类型。机械臂命令的 `param_values` 仍是字符串数组。完整命令和参数见 [ROS 接口文档](ros.md)。

HTTP 200 仅表示收到 ROS 响应，还需检查响应中的 `success` 和 `message`。服务发现和响应默认共等待 10 秒，可用 `/service?timeout=30` 修改；超时不会撤销已发送的 ROS 请求，重试前应确认设备状态。

## 五、发布 Topic

单次发布电机命令：

```bash
curl -X POST 'http://192.168.1.10:8000/v1/topics/publish' \
  -H 'Content-Type: application/json' \
  -d '{"topic":"/eu_can/command","message_type":"std_msgs/msg/String",
       "message":{"data":"{\"command\":\"control\",\"position\":1}"},"timeout":5}'
```

高频发布可连接 `ws://192.168.1.10:8000/v1/topics/publish/stream`，每次发送与上面的 POST 请求体相同的 JSON。训练主机先安装 `pip install websocket-client`：

```python
import json
from websocket import create_connection

payload = {
    'topic': '/eu_can/command',
    'message_type': 'std_msgs/msg/String',
    'message': {'data': json.dumps({'command': 'control', 'position': 1})},
    'timeout': 5,
}
ws = create_connection('ws://192.168.1.10:8000/v1/topics/publish/stream', timeout=10)
try:
    ws.send(json.dumps(payload))
    print(json.loads(ws.recv()))
    # 后续消息可继续在这个连接上发送，格式与 payload 相同
finally:
    ws.close()
```

每条消息按顺序处理，并返回一条 JSON：成功为 `{"published":true}`，失败为 `{"status":错误码,"detail":"原因"}`。建议收到本条回应后再发送下一条；每个连接最多缓存 32 条待处理消息，超出时会断开。断线后须自行重新连接，不会自动重发；若已发布但未收到回应，应先确认设备状态。成功只表示已发布，不表示电机已执行或到位；请根据状态话题确认。电机参数和状态见 [EU 电机开发手册](../eu-motor/docs.md)。

## 六、Action

提交机械臂 Action：

```bash
curl -X POST 'http://192.168.1.10:8000/v1/actions/send_goal' \
  -H 'Content-Type: application/json' \
  -d '{"action":"/arm_r/r/execute_action",
       "action_type":"assembly_interfaces/action/Execute",
       "goal":{"command":"fc_cartesian_control",
               "param_keys":["stiffness","desired_force"],
               "param_values":["[1000,1000,0,500,500,500]","[0,0,5,0,0,0]"]}}'
```

返回 HTTP 202 和 `id` 表示请求已提交；通过 `GET /v1/actions/{id}` 查询状态、反馈和结果，通过 `POST /v1/actions/{id}/cancel` 提交取消。取消被接受不代表已经停止，应继续查询。记录保存在网关进程中，重启后无法查询旧 `id`，最多保留 128 条，满时优先清除已完成记录。提交请求中的 `timeout` 是等待 Action 服务发现的时间，动作运行时限仍通过 `goal` 传入。

## 七、错误与时间

422 表示请求格式、ROS 名称或字段不正确；503 表示等待期间未发现服务或符合条件的 Topic 消息；504 表示等待 ROS 响应超时。ROS 浮点数中的 NaN 和无穷大在 JSON 中会转换为 `null`。

HTTP 与普通 ROS 通信均不保证实时性。实际控制周期、观测延迟和图像带宽需要在目标设备和网络中测量；跨主机比较时间戳时应先同步时钟。
