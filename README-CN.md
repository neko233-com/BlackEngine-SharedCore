# BlackEngine-SharedCore

[English](README.md) | 简体中文

BlackEngine 引擎、所有平台模块与玩法 Demo 共用的确定性零依赖基础库。纯 Wang、纯整数实现，适配 Hybrid AOT/WangLib 热更与帧同步回放。

## 能力

- **数学工具**：`Clamp`、`LerpInt`、`Approach`、`WrapInt`
- **确定性 RNG**：Park-Miller `NewRng`、`NextInt`、`NextRange`、`NextPermille`、`StateOf`、`RestoreRng`（支持状态保存/恢复用于回放）
- **固定步长时钟**：`NewClock`、`AdvanceMs` 带累加器、死亡螺旋保护与 `DroppedMs`、`AlphaPermille`
- **输入边沿**：`InputMap` 的 `SetAction`、`Pressed`、`Held`、`Released`、`EndInputFrame`，触摸/键盘/手柄后端共用
- **事件总线**：`On`、`Off`、`Emit`、`Drain`，按订阅主题做确定性 FIFO 投递
- **版本化存档信封**：`SealEnvelope`、`VerifyEnvelope`、`EnvelopeVersion`、`EnvelopePayload`（`BESC1|version|len|sha256|payload`）


## 有界事件邮箱（新增独立 API）

原有按订阅过滤的 `EventBus` 语义不变。需要避免游戏系统之间消息积压无限增长时，
使用单所有者 `EventMailbox`：固定驻留槽位、FIFO、显式背压、关闭后仍排空已接纳的消息。
不是线程安全 Channel、协程调度器、网络传输或订阅派发器。

- `NewEventMailbox(capacity, maxQueuedUtf8Bytes, maxEventUtf8Bytes)`：初始化 1–65,536 个槽位，
  排队逻辑 UTF-8 字节上限 1 字节至 64 MiB，单条消息最多 1 MiB（主题+内容），不得超过队列额度。
  主题需为 1–128 个 Unicode 标量。逻辑字节不等于实际内存/RSS。
- `PublishEvent(mailbox, topic, payload)`：返回 `Ok` 或明确的配置、关闭、主题、槽位、单条大小、
  字节额度拒绝状态。拒绝不修改存量消息和额度。
- `ReceiveEvent(mailbox)`：复制并返回队首，成功后清除退休槽位和额度；空队列返回 `Empty`，
  关闭且排空返回 `Closed`。上层自行决定重试、让出或丢弃策略。
- `CloseEventMailbox(mailbox)`：拒绝后续发送，但仍可按顺序取出所有已接纳消息。
  不提供取消/丢弃接口。内部槽位及计数为私有字段，只能用标量 getter 查询；
  取出结果通过 `IsOk()`、`GetCode()`、`GetTopic()`、`GetPayload()` 读取，不可修改其私有字段。

目标 Wang 1.1.0、CWANG=0，供 BlackEngine >=0.5.0 使用。当前 `wang-toolchain.toml` 仍声明 1.0.11，待 1.1.0 验收后迁移；
`blackengine-module.toml` 已正确声明 `>=0.5.0`；新增邮箱已在 Wang 1.1.0 macOS ARM64、CWANG=0 正式编译器做范围限定验证；不自动修改引擎 vendored 版本，
也不声称真实跨线程并发。

## 测试

```bash
wang test tests/SharedCore.test.wang
wang test --native tests/SharedCore.test.wang
```

历史基础用例报告 VM 与 native 6/6 通过；未重复运行旧用例。新增 `tests/EventMailbox.test.wang` 四个小用例已通过严格所有权检查（61 函数、2 模块、零诊断），
Source/WBC/native 各 4/4（零失败、跳过或不支持），仅执行受影响文件，非全平台发布验收。

## 使用

已 vendoring 到 BlackEngine 的 `packages/shared-core`，并作为共享能力接入全部 8 个平台模块。
