# R2C 消息 Timestamp 设计规范

> 版本：v1.0（草案）
> 适用范围：`cloudrobo-r2c` 子包所有上行/下行消息
> 涉及 proto：`heartbeat.proto`、`event.proto`、`observation.proto`、`current_state.proto`、`joint_state.proto`、`imu_state.proto`、`end_effector_state.proto`、`localization_state.proto`、`task_process.proto`、`data_upload_progress.proto`、`camera_capability.proto`、`data_quality_overview.proto`、`command.proto`、`action.proto`

## 1. 背景与目标

`cloudrobo-r2c` 的所有消息都携带时间戳字段，用于云端排序、延迟计算、告警生命周期追踪与数据回放。历史上这些字段在类型、单位、命名、赋值约定上不统一，导致使用者在赋值时无法确定"该传秒还是毫秒""该传 int 还是 Timestamp 对象""零值代表什么"。

本文档统一定义 timestamp 字段的形式、单位、命名、赋值方式与取值解释，作为编码与云端契约的权威依据。

**目标**：

- 所有消息的 timestamp 字段类型、单位、时区完全统一。
- 使用者能从本文档清楚知道：如何赋值、如何解释字段值、零值含义。
- 单一时间工具函数，消除重复定义。

## 2. 现状全景

### 2.1 类型二分

5 个消息使用 `google.protobuf.Timestamp`（结构体，seconds + nanos），10+ 个消息使用 `int64`（裸整数）。

| 消息 | proto 字段 | 类型 | 单位注释 |
|---|---|---|---|
| `Heartbeat` | `timestamp = 1` | `google.protobuf.Timestamp` | 无 |
| `ImuState` | `timestamp = 1` | `google.protobuf.Timestamp` | 无 |
| `EndEffectorState` | `timestamp = 1` | `google.protobuf.Timestamp` | 无 |
| `LocalizationState` | `timestamp = 1` | `google.protobuf.Timestamp` | 无 |
| `JointState` | `timestamp = 1` | `google.protobuf.Timestamp` | 无 |
| `Observations` | `timestamp = 1` | `int64` | 无 |
| `RuntimeState` | `timestamp = 2` | `int64` | 无 |
| `TaskProcess` | `timestamp = 4` | `int64` | "开始时间"（无单位） |
| `TaskNode` | `start_timestamp = 6` | `int64` | 无 |
| `ActionInfo` | `action_timestamp = 1` | `int64` | 无 |
| `ThinkInfo` | `think_timestamp = 5` | `int64` | 无 |
| `DataUploadProgress` | `timestamp = 2` | `int64` | 无 |
| `DataUploadItem` | `enqueue_time = 5` / `start_time = 6` | `int64` | "待确认" |
| `CameraCapability` | `timestamp = 3` | `int64` | "epoch milliseconds" |
| `Event` | `timestamp = 2` | `int64` | 无 |
| `Metadata` | `starts_at = 5` / `ends_at = 6` | `int64` | 无 |
| `DataQualityOverview` | `timestamp = 2` | `int64` | 无 |
| `CommandMessage` | `timestamp = 1` | `int64` | 无 |
| `Actions` | `timestamp = 1` | `int64` | "Timestamp of the inference" |

### 2.2 Python 层处理

- `normalize_proto_timestamp(value)`：`int` → `Timestamp.FromMilliseconds(value)`，输入按**毫秒**解释。
- `validate_timestamp(value)`：仅校验 `isinstance(int)` 且 `>= 0`，不校验上界、不排除 bool、不校验单位。
- `now_ms()` / `_now_ms()`：`int(time.time() * 1000)`，**重复定义 4 处**（`client/_time_utils.py`、`camera/camera_manager.py`、`camera/models.py`、`common/diagnostics.py`）。

## 3. 核心问题

| 问题 | 现状 | 后果 |
|---|---|---|
| 类型二分 | 5 个 `Timestamp` 结构体 + 10+ 个 `int64` | 同一语义两种表示；`Timestamp` 需 seconds/nanos 嵌套，赋值要 `FromMilliseconds`/`ToMilliseconds` 转换，前端/云端构造繁琐 |
| 单位隐式 | 仅 `camera_capability` 注释 "epoch milliseconds"，其余无注释 | 从代码推断全是毫秒，但使用者/云端无法从 proto 自证单位，易误用秒/微秒 |
| 命名混乱 | `timestamp` / `start_timestamp` / `action_timestamp` / `think_timestamp` / `enqueue_time` / `start_time` / `starts_at` / `ends_at` | `time` vs `timestamp` 后缀不一致；同义字段命名不统一 |
| 工具函数重复 | `_now_ms` / `now_ms` 定义 4 处 | 改单位/精度需改 4 处，易漂移 |
| 校验薄弱 | `validate_timestamp` 只查非负 | 0（未设置）与真实时间混淆；bool 误传不拦；未来日期不拦 |
| 零值语义不明 | proto3 `int64` 默认 0 | 0 是"未设置"还是"epoch 起始(1970)"？无约定 |
| 时区未约定 | epoch 毫秒隐含 UTC，但无文档 | 使用者可能误填本地时区时间 |

## 4. 统一设计原则

### 原则 1：统一类型为 `int64`

弃用 `google.protobuf.Timestamp`，全部消息的 timestamp 用 `int64`。

理由：
- `int64` 毫秒是 IoT/云端事实标准，跨语言零依赖（JS `Number` 精度到 2085 年足够，无需 BigInt）。
- `Timestamp` 结构体（seconds + nanos）赋值需 `FromMilliseconds`/`ToMilliseconds` 转换，序列化多一层嵌套，前端构造繁琐。
- `int64` 比较/差值直接算术运算（`t2 - t1` 即得毫秒差），`Timestamp` 需先转。
- 8 字节定长，比结构体紧凑。

### 原则 2：统一单位为 epoch 毫秒（UTC）

- 单位：**milliseconds since Unix epoch (1970-01-01 00:00:00 UTC)**。
- 时区：**UTC**，禁止填本地时区时间。
- 理由：毫秒兼顾精度与可读性；云端/数据库/前端普遍按毫秒处理；纳秒（ROS2 习惯）对云端过大且 JS 精度溢出。

### 原则 3：统一命名

| 语义 | 命名 | 说明 |
|---|---|---|
| 消息产生时间 | `timestamp` | 所有消息的主时间戳统一用此名 |
| 周期/事件起始 | `starts_at` | event 告警激活时间 |
| 周期/事件结束 | `ends_at` | event 告警解除时间（`0` = 激活中） |
| 语义化时间点 | `<role>_timestamp` | 如 `action_timestamp`、`think_timestamp`、`start_timestamp` |

统一用 `_timestamp` 后缀（不用 `_time`）：`enqueue_time` → `enqueue_timestamp`、`start_time` → `start_timestamp`。

### 原则 4：单一时间工具

合并 4 处 `_now_ms` 为 `common/time_utils.py` 的唯一 `now_ms()`，所有模块引用。

### 原则 5：零值语义

- `0` = **未设置/未知**，不当作有效时间。
- 主时间戳（`timestamp`）必须 `> 0`；可空字段（如 `ends_at`）允许 `0` 表示"尚未结束/激活中"。

## 5. 字段定义规范

### 5.1 定义

| 属性 | 规定 |
|---|---|
| proto 类型 | `int64` |
| 单位 | epoch milliseconds（自 1970-01-01 00:00:00 UTC 起的毫秒数） |
| 时区 | UTC |
| 取值范围 | `0` = 未设置；有效值 `> 0` |
| 赋值类型 | Python `int` |
| 序列化 | proto3 `int64`，8 字节定长 |

### 5.2 命名规范

- 主时间戳：`timestamp`。
- 生命周期起止：`starts_at` / `ends_at`。
- 语义化时间点：`<role>_timestamp`（如 `action_timestamp`）。
- 禁止用 `_time` 后缀、`_ts` 缩写、`_ms` 后缀（单位由本文档统一约定，不在字段名体现）。

## 6. 如何赋值

### 6.1 标准赋值

```python
from cloudrobo_r2c.common.time_utils import now_ms

# 所有消息的 timestamp 字段统一用 now_ms() 赋值
msg = Heartbeat(
    timestamp=now_ms(),
    status="RUNNING",
    mode="AUTO",
)
```

`now_ms()` 返回当前 UTC 时间的 epoch 毫秒（`int`）。

### 6.2 使用外部时间源

若时间来自外部（如硬件时钟、对齐过的传感器时间），直接传入 epoch 毫秒 int：

```python
msg = JointState(timestamp=sensor_epoch_ms, ...)
```

### 6.3 禁止的赋值方式

| 禁止 | 原因 |
|---|---|
| 传 `datetime` 对象 | 类型不符，需显式转换 |
| 传 `float` | 精度与类型不符 |
| 传秒/微秒/纳秒 | 单位不一致，会导致时间偏移 1000 倍或更多 |
| 传本地时区时间 | 破坏 UTC 约定，云端排序错乱 |
| 传 `Timestamp` 对象（统一后） | 类型已统一为 `int64` |
| 传 `0` 给主时间戳 | `0` 表未设置，非有效时间 |

### 6.4 从 `datetime` 转换

```python
from datetime import datetime, timezone

dt = datetime.now(timezone.utc)
epoch_ms = int(dt.timestamp() * 1000)
msg = Heartbeat(timestamp=epoch_ms, ...)
```

## 7. 如何取值解释

### 7.1 字段值含义

字段值是一个整数，表示从 1970-01-01 00:00:00 UTC 起经过的**毫秒数**。

例：`1730800000000` 表示 2024-11-05 16:26:40 UTC。

### 7.2 还原为可读时间

**Python**：
```python
from datetime import datetime, timezone

dt = datetime.fromtimestamp(timestamp / 1000, tz=timezone.utc)
print(dt.isoformat())  # 2024-11-05T16:26:40+00:00
```

**JavaScript**：
```javascript
new Date(timestamp).toISOString();  // "2024-11-05T16:26:40.000Z"
```

### 7.3 计算时间差

两个时间戳直接相减得到毫秒差：

```python
latency_ms = t2 - t1  # 毫秒
latency_s = (t2 - t1) / 1000.0  # 秒
```

### 7.4 零值解释

| 字段 | 值 | 解释 |
|---|---|---|
| `timestamp` | `0` | 未设置（校验应拒绝） |
| `starts_at` | `0` | 瞬时事件（无持续周期） |
| `ends_at` | `0` | 仍激活中 / 尚未结束 |

## 8. 校验规则

统一校验函数 `validate_timestamp_ms(value, allow_zero=False)`：

| 规则 | 说明 |
|---|---|
| `isinstance(value, int)` | 必须是 int |
| `not isinstance(value, bool)` | 排除 bool（Python 中 bool 是 int 子类） |
| `value >= 0` | 非负 |
| `allow_zero` 控制 `0` 是否合法 | 主时间戳 `allow_zero=False`；`ends_at` 等 `allow_zero=True` |
| `value <= now_ms() + 漂移容忍` | 建议校验上界（如 1 天），防止误填未来时间 |

## 9. 统一落地

### 9.1 单一时间工具

`common/time_utils.py`：

```python
"""Unified time utilities for r2c messages."""

from __future__ import annotations

import time


def now_ms() -> int:
    """Current UTC time in epoch milliseconds."""
    return int(time.time() * 1000)


def validate_timestamp_ms(value: int, allow_zero: bool = False) -> int:
    """Validate an epoch-millisecond timestamp."""
    if isinstance(value, bool) or not isinstance(value, int):
        raise TypeError(f"timestamp must be int, got {type(value).__name__}")
    if value < 0:
        raise ValueError(f"timestamp must be >= 0, got {value}")
    if not allow_zero and value == 0:
        raise ValueError("timestamp must be > 0 (0 means unset)")
    return value
```

删除 4 处重复的 `_now_ms` / `now_ms`，所有模块统一 import。

### 9.2 proto 注释统一

所有 `int64 timestamp` 字段加注释：

```proto
// 消息产生时间，epoch milliseconds (UTC)
int64 timestamp = 1;
```

### 9.3 统一后 proto 示例

```proto
message Heartbeat {
  // 消息产生时间，epoch milliseconds (UTC)
  int64 timestamp = 1;
  string source = 2;
  string status = 3;
  string mode = 4;
  repeated int32 error_code = 5;
  BatteryStatus battery = 6;
}

message Event {
  string source = 1;
  // 消息产生时间，epoch milliseconds (UTC)
  int64 timestamp = 2;
  string event_id = 3;
  repeated Metadata metadata = 4;
}

message Metadata {
  string abstract = 1;
  string type = 2;
  string severity = 3;
  string content = 4;
  // 告警起始，epoch milliseconds (UTC)；0 表示瞬时事件
  int64 starts_at = 5;
  // 告警结束，epoch milliseconds (UTC)；0 表示仍激活中
  int64 ends_at = 6;
  int32 error_code = 7;
}
```

## 10. 迁移路径

1. **新增 `common/time_utils.py`**：唯一 `now_ms()` + `validate_timestamp_ms()`，删除 4 处重复定义。
2. **wrapper 层统一对外接口**：所有 `from_dict` 接受 int 毫秒；`Timestamp` 类消息内部 `normalize_proto_timestamp` 仍做转换，但对用户透明（输入输出都是 int 毫秒）。
3. **proto 注释统一**：所有 `int64 timestamp` 字段加注释 `// epoch milliseconds (UTC)`；`Timestamp` 字段加注释说明"输入按毫秒"。
4. **命名收敛**：`enqueue_time` → `enqueue_timestamp`、`start_time` → `start_timestamp`（field number 不变，仅改名注释，二进制兼容）。
5. **proto 类型统一（需云端协调）**：将 5 个 `google.protobuf.Timestamp` 字段改为 `int64`，与云端同版本切换；切换前 wrapper 层已统一为 int 毫秒接口，业务代码无需改动。
6. **校验增强**：`validate_timestamp` 替换为 `validate_timestamp_ms`，加上界与 bool 排除。

## 11. 速查表

| 问题 | 答案 |
|---|---|
| 字段类型？ | `int64` |
| 单位？ | epoch milliseconds（毫秒） |
| 时区？ | UTC |
| 怎么赋值当前时间？ | `timestamp=now_ms()` |
| 能传秒吗？ | 不能，必须毫秒 |
| 能传 datetime 吗？ | 不能，需 `int(dt.timestamp()*1000)` 转换 |
| `0` 代表什么？ | 未设置/未知（主时间戳禁止；`ends_at` 表示激活中） |
| 两个时间戳相减？ | 直接相减，结果单位是毫秒 |
| JS 怎么还原？ | `new Date(timestamp)` |
| Python 怎么还原？ | `datetime.fromtimestamp(timestamp/1000, tz=timezone.utc)` |
