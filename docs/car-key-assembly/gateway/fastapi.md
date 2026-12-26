# FastAPI 接口

`assembly_gateway` 将 ROS Service、Topic 和 Action 暴露为 HTTP 接口。网关运行在已安装 ROS 接口类型、并与资源节点处于同一 ROS 域的主机上；客户端无需安装 ROS。设备名称、命令、参数和单位见 [ROS 接口](ros.md)。

在已加载 ROS 和工作空间环境的终端启动：

```bash
ros2 run assembly_gateway gateway
```

默认监听 `0.0.0.0:8000`，可用 `--host`、`--port` 修改。网关没有内置认证，应限制可访问该端口的网络。下文使用 `http://127.0.0.1:8000`；从其他主机访问时替换为控制主机地址。`GET /health` 返回 `{"status":"ok"}`，只表示网关进程可响应；`/docs` 提供交互式接口文档。

所有请求体均为 JSON 对象，不支持未定义字段。带 `timeout` 的参数单位均为秒，必须大于 0；ROS 名称和类型需与实际运行的节点一致。

| 场景 | 接口 |
| --- | --- |
| 调用 Service | `POST /service` |
| 读取 Topic | `POST /v1/topics/read`、`POST /v1/topics/read/binary` |
| 持续接收 Topic | `POST /v1/topics/stream`（SSE） |
| 发布 Topic | `POST /v1/topics/publish`、`WS /v1/topics/publish/stream` |
| 提交、查询、取消 Action | `POST /v1/actions/send_goal`、`GET /v1/actions/{id}`、`POST /v1/actions/{id}/cancel` |

## 调用 Service

`POST /service?timeout=10` 自动发现 ROS 服务类型。`timeout` 是 URL 查询参数，默认 10 秒，服务发现和等待响应共用这一时限。

| 请求字段 | 说明 |
| --- | --- |
| `service` | 必填，完整 ROS 服务名 |
| `request` | 必填，原 ROS 请求字段组成的对象；无字段时传 `{}` |

```bash
curl -X POST 'http://127.0.0.1:8000/service?timeout=5' \
  -H 'Content-Type: application/json' \
  -d '{"service":"/arm_l/l/get_state","request":{"type":"robot_status"}}'
```

响应是 ROS 服务响应的 JSON 表示。HTTP 200 只表示收到响应，仍需检查 ROS 的 `success`、`message` 等字段。机械臂 `execute` 的请求示例为 `{"command":"enable","param_keys":[],"param_values":[]}`，参数值仍是字符串数组。停止命令使用独立的 `<arm>/stop` 服务。

末端使用独立的 `<arm>/eef/execute` 服务，可与机械臂运动请求并发。例如打开左臂末端：

```bash
curl -X POST 'http://127.0.0.1:8000/service?timeout=30' \
  -H 'Content-Type: application/json' \
  -d '{"service":"/arm_l/l/eef/execute","request":{"command":"eef_open"}}'
```

支持 `eef_open`、`eef_close`、`gripper_move` 和 `suction_jog`；参数与 [ROS 末端命令](ros.md)相同。实际并发能力取决于设备和厂商 SDK。

带多个运动参数的请求示例如下：`pose` 为圆弧终点，`aux` 为中间点，分别作为**字符串**放入 `param_values`，其顺序须与 `param_keys` 对应。该请求会控制机械臂运动，点位和速度需按现场调整。

```bash
curl -X POST 'http://127.0.0.1:8000/service?timeout=30' \
  -H 'Content-Type: application/json' \
  -d '{"service":"/arm_l/l/execute",
       "request":{"command":"move_c",
                  "param_keys":["pose","aux","speed","zone"],
                  "param_values":["[0.40,0.10,0.30,3.14,0,0]",
                                  "[0.45,0.05,0.30,3.14,0,0]","50","0"]}}'
```

服务响应超时不会撤销已发送的 ROS 请求；重试前应检查设备状态，避免重复执行。

## 接收 Topic

### 单次读取

`POST /v1/topics/read` 返回最近一条完整消息：

| 请求字段 | 默认值 | 说明 |
| --- | --- | --- |
| `topic` | 必填 | 完整 ROS 话题名 |
| `message_type` | 必填 | 例如 `assembly_interfaces/msg/Observation` |
| `qos` | `sensor_data` | `sensor_data` 或 `reliable`，须与发布端兼容 |
| `timeout` | `10` | 等待符合条件的消息的最长时间 |
| `max_age` | 不限制 | 可选，网关缓存的最大年龄，单位秒，必须大于 0 |

```bash
curl -X POST 'http://127.0.0.1:8000/v1/topics/read' \
  -H 'Content-Type: application/json' \
  -d '{"topic":"/arm_l/l/observation",
       "message_type":"assembly_interfaces/msg/Observation",
       "qos":"reliable","timeout":5,"max_age":0.5}'
```

响应为 `{"message":{...},"gateway":{"received_unix":...,"age_ms":...}}`。`received_unix` 是网关收到消息的 Unix 时间，`age_ms` 是返回时的缓存年龄。不传 `max_age` 时可能返回旧缓存；等待超时且无符合条件的消息时返回 503。

`POST /v1/topics/read/binary` 接受相同参数，另可传 `field`（默认 `data`），返回该顶层字节数组的原始内容，类型为 `application/octet-stream`。响应头 `X-Gateway-Age-Ms`、`X-Gateway-Received-Unix` 提供缓存信息；不包含 ROS 消息的其他字段。

```bash
# 保存一帧 RealSense 深度图（depth_transport: png）
curl -X POST 'http://127.0.0.1:8000/v1/topics/read/binary' \
  -H 'Content-Type: application/json' \
  -d '{"topic":"/camera/rs/depth/image_raw/compressed",
       "message_type":"sensor_msgs/msg/CompressedImage","timeout":5,"max_age":0.5}' \
  -o depth.png
```

### SSE 持续接收

`POST /v1/topics/stream` 使用上表中的 `topic`、`message_type`、`qos`；不接受单次读取的 `timeout` 和 `max_age`。可选 `binary_field` 指定一个顶层字节数组字段，将其以 Base64 字符串放入消息 JSON，其余字段保留。

```bash
curl -N -X POST 'http://127.0.0.1:8000/v1/topics/stream' \
  -H 'Content-Type: application/json' \
  -d '{"topic":"/arm_l/l/observation",
       "message_type":"assembly_interfaces/msg/Observation","qos":"reliable"}'
```

每条消息格式为 `data: {JSON}`，JSON 包含 `message` 和 `gateway`；后者提供 `received_unix`、`age_ms`、`sequence`。指定 `binary_field` 时，`gateway` 还包含 `binary_field` 和 `binary_encoding=base64`。例如订阅相机图像时指定 `"binary_field":"data"`，客户端需对 `message.data` 做 Base64 解码。

连接只接收建立后的新消息；无新消息时每 15 秒发送注释心跳。慢客户端可能跳过中间消息，断线后须重新连接，不会补发。心跳不代表设备仍在发布；`age_ms` 不包括后续网络和客户端缓冲时间。若经过反向代理，需关闭响应缓冲。

### 常用 Topic

| 数据 | Topic 示例 | `message_type` | `qos` |
| --- | --- | --- | --- |
| 机械臂观测 | `/arm_l/l/observation` | `assembly_interfaces/msg/Observation` | `reliable` |
| 触觉传感器 | `/sensor/tashan/sensor_data` | `assembly_interfaces/msg/Sensor` | `reliable` |
| EU 电机状态 | `/eu_can/status` | `std_msgs/msg/String` | `reliable` |
| 相机深度图（PNG） | `/camera/rs/depth/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `sensor_data` |
| RealSense 深度图 | `/camera/rs/depth/image_raw/compressed` | `sensor_msgs/msg/CompressedImage` | `sensor_data` |
| 相机参数 | `/camera/rs/color/camera_info`、`/camera/rs/depth/camera_info` | `sensor_msgs/msg/CameraInfo` | `sensor_data` |

触觉的 `message.data_json` 和电机的 `message.data` 本身是 JSON 字符串，需再次解析。相机深度格式、单位及各 Topic 字段见 [ROS 接口](ros.md)。

## 发布 Topic

`POST /v1/topics/publish` 的请求字段如下；网关等待发现订阅者后发布。

| 请求字段 | 默认值 | 说明 |
| --- | --- | --- |
| `topic` | 必填 | 完整 ROS 话题名 |
| `message_type` | 必填 | ROS 消息类型，例如 `std_msgs/msg/String` |
| `message` | `{}` | 原 ROS 消息字段组成的对象 |
| `timeout` | `10` | 等待订阅者的最长时间 |

```bash
curl -X POST 'http://127.0.0.1:8000/v1/topics/publish' \
  -H 'Content-Type: application/json' \
  -d '{"topic":"/eu_can/command","message_type":"std_msgs/msg/String",
       "message":{"data":"{\"command\":\"control\",\"position\":1}"},"timeout":5}'
```

成功返回 `{"published":true}`，只表示已发布；电机是否接受命令和到位需查看状态。电机参数见 [EU 电机开发手册](../eu-motor/docs.md)。

持续发布可连接 `ws://127.0.0.1:8000/v1/topics/publish/stream`，每条文本帧发送与上述 POST 相同的 JSON。安装客户端库 `python3 -m pip install websocket-client` 后，例如：

```python
import json
from websocket import create_connection

request = {
    'topic': '/eu_can/command',
    'message_type': 'std_msgs/msg/String',
    'message': {'data': json.dumps({'command': 'control', 'position': 1})},
    'timeout': 5,
}
ws = create_connection('ws://127.0.0.1:8000/v1/topics/publish/stream', timeout=10)
try:
    ws.send(json.dumps(request))
    print(json.loads(ws.recv()))
finally:
    ws.close()
```

每条帧按顺序处理并回复 `{"published":true}` 或 `{"status":错误码,"detail":"原因"}`。建议收到一条回复后再发送下一条；单连接最多缓存 32 条待处理消息，溢出会断开连接。断线后需自行重连；如果消息可能已发布，重发前先确认设备状态。

## Action

`POST /v1/actions/send_goal` 的请求字段：

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `action` | 必填 | 完整 Action 名称 |
| `action_type` | 必填 | ROS Action 类型 |
| `goal` | `{}` | 原 ROS Goal 字段组成的对象 |
| `timeout` | `10` | 等待 Action 服务发现的最长时间，不是动作运行时限 |

```bash
# 示例会启动力控，参数需根据现场调整
curl -X POST 'http://127.0.0.1:8000/v1/actions/send_goal' \
  -H 'Content-Type: application/json' \
  -d '{"action":"/arm_l/l/execute_action",
       "action_type":"assembly_interfaces/action/Execute",
       "goal":{"command":"fc_cartesian_control",
               "param_keys":["stiffness","desired_force","run_timeout"],
               "param_values":["[1000,1000,500,500,500,500]","[0,0,5,0,0,0]","10"]}}'
```

参数较多时同样将 ROS Goal 填入 `goal`。例如，下面的条件力控在工具坐标系下设置期望力，等待力超出指定范围或等待 20 秒后结束。请求中的 `timeout` 为服务发现时限，`condition_timeout` 才是力条件的等待时限；执行前需按现场调整力、刚度和阈值。

```bash
curl -X POST 'http://127.0.0.1:8000/v1/actions/send_goal' \
  -H 'Content-Type: application/json' \
  -d '{"action":"/arm_l/l/execute_action",
       "action_type":"assembly_interfaces/action/Execute", "timeout":10,
       "goal":{"command":"fc_cartesian_control",
               "param_keys":["toolset","frame_type","control_type","stiffness","desired_force",
                             "enable_condition","force_range","is_inside","condition_timeout"],
               "param_values":["tool_eef","tool","1","[1000,1000,500,500,500,500]","[0,0,4,0,0,0]",
                               "1","[-20,20,-20,20,-8,8]","1","20"]}}'
```

HTTP 202 表示 Goal 已提交，返回记录包含 `id`、`action`、`action_type`、`state`、`feedback`、`result` 和 `cancel`。将返回的 `id` 填入以下路径：

- `GET /v1/actions/{id}`：查询最新状态、反馈和结果。常见状态有 `pending`、`accepted`、`executing`、`canceling`、`succeeded`、`canceled`、`aborted`、`rejected`。
- `POST /v1/actions/{id}/cancel`：提交取消，返回 202 表示请求已提交；继续查询 `cancel`、`state` 和 `result` 以确认最终结果。Goal 尚未确认接受或已经完成时返回 409。

例如，将提交 Goal 返回的 `id` 填入 `ACTION_ID`，查询、取消并再次查询：

```bash
ACTION_ID='替换为返回的 id'
curl "http://127.0.0.1:8000/v1/actions/$ACTION_ID"
curl -X POST "http://127.0.0.1:8000/v1/actions/$ACTION_ID/cancel"
curl "http://127.0.0.1:8000/v1/actions/$ACTION_ID"
```

记录只保存在网关进程中，重启后无法查询旧 ID；最多保留 128 条，满时优先清除已完成记录。力控运行时限和具体参数由 Goal 传入，见 [ROS 力控接口](ros.md)。

## 错误响应

网关错误通常返回 `{"detail":"原因"}`：

| HTTP 状态码 | 含义 |
| --- | --- |
| `422` | 参数、ROS 名称、消息类型或字段无效 |
| `404` | Action ID 不存在 |
| `409` | 状态冲突，或同名服务发现多个类型 |
| `429` | Action 记录已满且没有可清理的完成记录 |
| `502` | ROS 客户端创建、提交或调用失败 |
| `503` | 等待期间服务、Action、订阅者或符合条件的消息不可用 |
| `504` | 等待 ROS 响应超时；远端请求可能仍在执行 |

ROS 消息中的 NaN 和无穷大在 JSON 中转换为 `null`。HTTP 与普通 ROS 通信均不保证实时性，跨主机比较时间戳前应同步时钟。
