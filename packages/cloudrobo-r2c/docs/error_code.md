# R2C Error Code 设计规范

> 版本：v1.0（草案）
> 适用范围：`cloudrobo-r2c` 子包及其与云端的消息契约
> 涉及 proto：`heartbeat.proto`、`event.proto`

## 1. 背景与目标

`cloudrobo-r2c` 在连接、相机推流、鉴权、机器人硬件等多个域都会产生错误，并通过 **heartbeat**（周期状态快照）与 **event**（事件流）两条通道上报云端。历史上各域独立定义错误码，导致类型不统一、定义分散、语义边界模糊。本文档统一定义 `error_code` 的形式、码段、通道分工与落地方式，作为后续编码与云端契约的权威依据。

**目标**：

- 单一权威码表，所有模块引用同一来源。
- proto 友好、跨语言、可进 `int32` 字段无需转换。
- 码值自描述来源域，便于调试与扩展。
- 明确 heartbeat / event 两条通道的语义分工。

## 2. 现状全景与问题

### 2.1 现有定义（5 处，3 种类型）

| # | 位置 | 类型 | 值例 | 载体 |
|---|---|---|---|---|
| 1 | `common/protos/heartbeat.proto:32` | `repeated int32` | (无枚举) | heartbeat 活跃错误列表 |
| 2 | `camera/enums.py:32` `ErrorCode` | `str, Enum` | `"WSS_CONNECT_FAILED"` | event `Metadata.content` JSON |
| 3 | `common/diagnostics.py:22` `LastErrorCategory` | `str` 常量 | `"NETWORK"` | `ConnectionInfo.last_error_category` |
| 4 | `camera/models.py:31` | `str` 形参 | `""` | `build_command_result_event` → event content JSON |
| 5 | `robots/tsd/...:116` `RobException` | 厂商 `int` | `-99` | 厂商私有 |

> 注：`event.proto` 本身**没有** `error_code` 字段，错误码作为字符串藏在 `Metadata.content` 的 JSON 中。

### 2.2 核心问题

| 问题 | 后果 | 成因 |
|---|---|---|
| 类型三分：int32 / str Enum / str 常量并存 | camera 的 str 码无法填入 heartbeat 的 int32 字段，需额外转换 | 各模块独立设计，无顶层约束 |
| heartbeat int32 无枚举 | 上层裸填魔法数字，无 schema、无校验、无文档 | proto 先定义字段，码表未跟进 |
| 定义分散 | 无法从码值判断来源域；新增域无规范 | 缺少单一权威码表 |
| event 错误码藏在 JSON content | 云端需二次解析，无 proto 约束，易拼写漂移 | event.proto 未设一等字段 |
| 无 0/OK 与通用码约定 | 成功态靠空串或省略，语义不统一 | 未对齐标准状态码模型 |
| heartbeat/event 语义边界模糊 | 同一错误是否双通道上报、谁清除，无规范 | 缺少通道分工设计 |
| 厂商码（-99）混入 | 跨厂商不可解释，污染统一码空间 | 未隔离厂商私有码 |

## 3. 设计原则

### 原则 1：单一权威码表，`IntEnum`

在 `common/enums.py` 定义唯一的 `R2cErrorCode(IntEnum)`，所有模块引用。`int` 是 proto/跨语言最通用类型，可直接进 `int32` 字段；`IntEnum` 在 Python 里既是名字又是数值，序列化/日志/比较皆宜。str Enum 无法进 proto int32 字段，且跨语言枚举名不稳定。

### 原则 2：分段命名空间（千位分段）

码值自描述来源域，调试时一眼可辨；新增模块分配新千位段，不触碰已有码；避免不同域码值碰撞。相比 32-bit 位运算分段，千位分段对人类可读、可记忆，且 int32 容量绰绰有余。

### 原则 3：`0 = OK`，正数 = 错误，负数 = 厂商私有

对齐 gRPC/HTTP 习惯（0 表成功），让"无错误"有确定值而非空串/省略；负数隔离厂商私有码，明确不进统一码表、不跨厂商解释。

### 原则 4：proto 一等字段，不藏 JSON

一等字段有 schema 约束、强类型、云端可直接 switch；藏 JSON content 需二次解析、无校验、易漂移。event 应加 `int32 error_code` 一等字段。

### 原则 5：双通道语义分工

- **heartbeat**：高频周期快照，只放"当前活跃错误"。
- **event**：事件流，放"一次性事件 + 告警生命周期（raise/clear）"。

同一持续态错误在 heartbeat 每拍携带，恢复后下拍清除；一次性事件只进 event。避免双通道重复上报同一语义。

## 4. 统一码段方案

```
0            OK（无错误）
1xxx         连接 / 传输（transport）
2xxx         相机（camera）
3xxx         机器人硬件（robot）
4xxx         鉴权 / 凭证（auth）
5xxx         数据 / 采集（data）
9xxx         系统 / 通用（system）
负数         厂商私有，不进统一码表
```

## 5. 完整码表

### 5.1 系统 / 通用（9xxx）

| 码值 | 符号名 | 含义 | 通道 |
|---|---|---|---|
| 0 | `OK` | 无错误 | — |
| 9001 | `SYS_INTERNAL` | 内部错误（应优先细化为具体码） | event |
| 9002 | `SYS_UNKNOWN` | 未知/未分类错误（兜底） | heartbeat |

### 5.2 连接 / 传输（1xxx）

| 码值 | 符号名 | 含义 | 现状映射 | 通道 |
|---|---|---|---|---|
| 1001 | `TRANSPORT_NETWORK` | 网络不可达/断连 | `LastErrorCategory.NETWORK` | heartbeat |
| 1002 | `TRANSPORT_HANDSHAKE` | TLS/mTLS 握手失败或凭证失效 | `HANDSHAKE` | heartbeat |
| 1003 | `TRANSPORT_GATEWAY` | 网关鉴权/权限拒绝 | `GATEWAY` | heartbeat |
| 1004 | `TRANSPORT_CONNECT` | 连接建立失败（综合） | `CONNECT` | heartbeat |
| 1005 | `TRANSPORT_CONFIG` | 连接配置非法 | `CONFIG` | heartbeat |

### 5.3 相机（2xxx）

| 码值 | 符号名 | 含义 | 现状映射 | 通道 |
|---|---|---|---|---|
| 2001 | `CAMERA_NOT_FOUND` | 相机未找到 | `ErrorCode.CAMERA_NOT_FOUND` | event |
| 2002 | `CAMERA_BUSY` | 相机忙 | `CAMERA_BUSY` | event |
| 2003 | `CAMERA_ENCODER_INIT_FAILED` | 编码器初始化失败 | `ENCODER_INIT_FAILED` | heartbeat + event |
| 2004 | `CAMERA_WSS_CONNECT_FAILED` | WSS/RTC 推流通道连接失败 | `WSS_CONNECT_FAILED` | heartbeat + event |
| 2005 | `CAMERA_BITRATE_EXCEEDED` | 码率超限被服务端踢除 | `BITRATE_EXCEEDED` | heartbeat + event |
| 2006 | `CAMERA_RESOLUTION_UNSUPPORTED` | 分辨率/格式不支持 | `RESOLUTION_NOT_SUPPORTED` | event |
| 2007 | `CAMERA_RESOURCE_INSUFFICIENT` | 内存/帧源等资源不足 | `RESOURCE_INSUFFICIENT` | heartbeat + event |
| 2008 | `CAMERA_PUBLISH_TIMEOUT` | 推流超时 | `PUBLISH_TIMEOUT` | event |
| 2010 | `CAMERA_START_FAILED` | 启动相机失败 | `CAMERA_START_FAILED` | event |
| 2011 | `CAMERA_STOP_FAILED` | 停止相机失败 | `CAMERA_STOP_FAILED` | event |
| 2020 | `CAMERA_ALREADY_ACTIVE` | 已激活（幂等命中，非错误） | `ALREADY_ACTIVE` | event (INFO) |
| 2021 | `CAMERA_NOT_ACTIVE` | 未激活（幂等命中，非错误） | `NOT_ACTIVE` | event (INFO) |

### 5.4 机器人硬件（3xxx）

| 码值 | 符号名 | 含义 | 通道 |
|---|---|---|---|
| 3001 | `ROBOT_DISCONNECTED` | 机器人连接断开 | heartbeat |
| 3002 | `ROBOT_COMM_TIMEOUT` | 机器人通信超时 | heartbeat |
| 3003 | `ROBOT_ESTOP` | 急停激活 | heartbeat |
| 3004 | `ROBOT_NOT_READY` | 机器人未就绪（未上电/未使能） | heartbeat |
| 3999 | `ROBOT_VENDOR_ERROR` | 厂商 SDK 异常（翻译自厂商私有码，原始码放 event content） | heartbeat + event |

### 5.5 鉴权 / 凭证（4xxx）

| 码值 | 符号名 | 含义 | 现状映射 | 通道 |
|---|---|---|---|---|
| 4001 | `AUTH_JWT_INVALID` | JWT 无效 | `ErrorCode.JWT_INVALID` | heartbeat |
| 4002 | `AUTH_JWT_EXPIRED` | JWT 已过期 | `JWT_EXPIRED` | heartbeat |

### 5.6 数据 / 采集（5xxx）

> 预留段，待 `cloudrobo_ingestion` / 数据采集相关错误后续补充。

## 6. Proto 与 Python 落地

### 6.1 单一码表

`common/enums.py`：

```python
from enum import IntEnum

class R2cErrorCode(IntEnum):
    OK = 0
    # 连接 / 传输
    TRANSPORT_NETWORK = 1001
    TRANSPORT_HANDSHAKE = 1002
    TRANSPORT_GATEWAY = 1003
    TRANSPORT_CONNECT = 1004
    TRANSPORT_CONFIG = 1005
    # 相机
    CAMERA_NOT_FOUND = 2001
    CAMERA_BUSY = 2002
    CAMERA_ENCODER_INIT_FAILED = 2003
    CAMERA_WSS_CONNECT_FAILED = 2004
    CAMERA_BITRATE_EXCEEDED = 2005
    CAMERA_RESOLUTION_UNSUPPORTED = 2006
    CAMERA_RESOURCE_INSUFFICIENT = 2007
    CAMERA_PUBLISH_TIMEOUT = 2008
    CAMERA_START_FAILED = 2010
    CAMERA_STOP_FAILED = 2011
    CAMERA_ALREADY_ACTIVE = 2020
    CAMERA_NOT_ACTIVE = 2021
    # 机器人
    ROBOT_DISCONNECTED = 3001
    ROBOT_COMM_TIMEOUT = 3002
    ROBOT_ESTOP = 3003
    ROBOT_NOT_READY = 3004
    ROBOT_VENDOR_ERROR = 3999
    # 鉴权
    AUTH_JWT_INVALID = 4001
    AUTH_JWT_EXPIRED = 4002
    # 系统
    SYS_INTERNAL = 9001
    SYS_UNKNOWN = 9002
```

所有模块统一 import，删除 `camera/enums.ErrorCode` 与 `diagnostics.LastErrorCategory` 的错误码定义（保留 category 的非错误分类语义可另立）。

### 6.2 Proto 层

- `heartbeat.proto`：`repeated int32 error_code = 5;` 保持不变，填 `R2cErrorCode` 的 int 值；空列表或全 `0` 表无活跃错误。
- `event.proto`：`Metadata` **新增** `int32 error_code = 7;` 一等字段（field number 7 未占用），`content` JSON 过渡期保留 `error_code` 字符串以向后兼容，后续废弃。

```proto
message Metadata {
  string abstract = 1;
  string type = 2;
  string severity = 3;
  string content = 4;
  int64 starts_at = 5;
  int64 ends_at = 6;
  int32 error_code = 7;  // 新增：统一错误码（R2cErrorCode）
}
```

### 6.3 厂商私有码

`RobException.error_code`（如 `-99`）**不进** `R2cErrorCode`；在 robot adapter 边界翻译为 `ROBOT_VENDOR_ERROR = 3999`，原始厂商码放进 event 的 `content` JSON，避免污染统一码空间。

## 7. 双通道语义规范

### 7.1 heartbeat 通道

- 语义：**当前活跃的持续态错误集合**。
- 频率：随心跳周期每拍上报。
- 清除：错误恢复后，下一拍从 `error_code` 列表中移除。
- 只放持续态码（见第 8 章），不放一次性事件。

### 7.2 event 通道

- 语义：**一次性事件 + 告警生命周期**。
- 命令执行结果：`type=event`，瞬时（`starts_at=0, ends_at=0`）。
- 告警：`type=alarm`，`raise` 时 `ends_at=0`（激活中），`clear` 时 `ends_at>0`（解除）。
- 复用现有 `_report_alarm` / `_clear_alarm` 机制。

### 7.3 双通道协调

同一持续态错误（如 `CAMERA_WSS_CONNECT_FAILED`）可同时走两条通道，语义不冲突：

- heartbeat：表"现在还在错"（每拍携带，恢复后下拍清除）。
- event：表"何时开始错 / 何时结束错"（raise/clear 一次性事件）。

一次性事件（如 `CAMERA_START_FAILED`）只进 event，不进 heartbeat。

## 8. 迁移路径

1. 新增 `common/enums.py::R2cErrorCode`，建立 `camera.ErrorCode` / `LastErrorCategory` → `R2cErrorCode` 的映射函数。
2. heartbeat provider 改为输出 `R2cErrorCode` int 列表（按第 9 章筛选持续态）。
3. event `Metadata` 加 `error_code` 一等字段，`build_command_result_event` / `build_alarm_event` 同时写 int 字段与旧 JSON content（双写过渡）。
4. 各模块改用 `R2cErrorCode`，旧 str Enum 标 deprecated 但保留别名一个版本周期。
5. 厂商码在 robot adapter 边界翻译为 `3999`，统一码表不收负数。
6. 云端协调：确认云端按 int32 一等字段解析后，下个版本移除 content JSON 中的 `error_code` 字符串。

---

## 9. Heartbeat error_code 定义清单

> 本章专列适合放入 `heartbeat.error_code`（`repeated int32`）的错误码。
> 筛选标准：**持续态错误**——在恢复前每拍都应携带，恢复后下拍清空。
> 一次性、幂等命中、瞬时命令结果不在此列，应走 event 通道。

| 码值 | 符号名 | 域 | 含义 | 现状映射 | 清除条件 |
|---|---|---|---|---|---|
| 1001 | `TRANSPORT_NETWORK` | 连接 | 网络不可达/断连 | `LastErrorCategory.NETWORK` | 重连成功 |
| 1002 | `TRANSPORT_HANDSHAKE` | 连接 | TLS/mTLS 握手失败或凭证失效 | `HANDSHAKE` | 握手通过 |
| 1003 | `TRANSPORT_GATEWAY` | 连接 | 网关鉴权/权限拒绝 | `GATEWAY` | 鉴权通过 |
| 1004 | `TRANSPORT_CONNECT` | 连接 | 连接建立失败（综合） | `CONNECT` | 连接建立 |
| 1005 | `TRANSPORT_CONFIG` | 连接 | 连接配置非法 | `CONFIG` | 配置修正 |
| 2003 | `CAMERA_ENCODER_INIT_FAILED` | 相机 | 编码器初始化失败，推流链路不可用 | `ErrorCode.ENCODER_INIT_FAILED` | 重新初始化成功 |
| 2004 | `CAMERA_WSS_CONNECT_FAILED` | 相机 | WSS/RTC 推流通道连接失败 | `WSS_CONNECT_FAILED` | 推流通道恢复 |
| 2005 | `CAMERA_BITRATE_EXCEEDED` | 相机 | 码率超限被服务端踢除 | `BITRATE_EXCEEDED` | 重新推流成功 |
| 2007 | `CAMERA_RESOURCE_INSUFFICIENT` | 相机 | 内存/帧源等资源不足 | `RESOURCE_INSUFFICIENT` | 资源释放后可用 |
| 3001 | `ROBOT_DISCONNECTED` | 机器人 | 机器人连接断开 | (新增) | 机器人重连 |
| 3002 | `ROBOT_COMM_TIMEOUT` | 机器人 | 机器人通信超时 | (新增) | 通信恢复 |
| 3003 | `ROBOT_ESTOP` | 机器人 | 急停激活 | (新增) | 急停释放 |
| 3004 | `ROBOT_NOT_READY` | 机器人 | 机器人未就绪（未上电/未使能） | (新增) | 进入就绪态 |
| 3999 | `ROBOT_VENDOR_ERROR` | 机器人 | 厂商 SDK 异常（翻译自厂商私有码如 `-99`，原始码放 event content） | `RobException(-99)` | 厂商异常清除 |
| 4001 | `AUTH_JWT_INVALID` | 鉴权 | JWT 无效 | `ErrorCode.JWT_INVALID` | 重新下发有效 JWT |
| 4002 | `AUTH_JWT_EXPIRED` | 鉴权 | JWT 已过期 | `JWT_EXPIRED` | 续签成功 |
| 9002 | `SYS_UNKNOWN` | 系统 | 未知/未分类错误（兜底） | `LastErrorCategory.UNKNOWN` | 错误消除 |

### 9.1 不适合 heartbeat 的码（应走 event 通道）

| 码值 | 符号名 | 理由 |
|---|---|---|
| 2001 | `CAMERA_NOT_FOUND` | 配置缺失，一次性事件 |
| 2002 | `CAMERA_BUSY` | 瞬时占用，一次性事件 |
| 2006 | `CAMERA_RESOLUTION_UNSUPPORTED` | 配置不支持，一次性事件 |
| 2008 | `CAMERA_PUBLISH_TIMEOUT` | 推流超时，一次性命令结果 |
| 2010 | `CAMERA_START_FAILED` | 命令执行结果 |
| 2011 | `CAMERA_STOP_FAILED` | 命令执行结果 |
| 2020 | `CAMERA_ALREADY_ACTIVE` | 幂等命中，非错误 |
| 2021 | `CAMERA_NOT_ACTIVE` | 幂等命中，非错误 |
| 9001 | `SYS_INTERNAL` | 过于笼统，应细化为具体码后再决定通道 |

### 9.2 约定

- `error_code` 为空列表或全 `0` 表无活跃错误。
- 同一持续态错误同时走 heartbeat（每拍携带）与 event（raise/clear 生命周期），不冲突。
- 厂商私有码（负数）不直接进 heartbeat，须在 robot adapter 边界翻译为 `3999`。
