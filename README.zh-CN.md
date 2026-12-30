# rtos

[English](README.md) | 简体中文

零 GC、100% 安全纯 Lin 实现的确定性实时操作系统（RTOS）内核核心，面向裸机无运行时环境（`--bare`、`aarch64-none`、`riscv64-none`）、WebAssembly 以及宿主仿真环境。零堆分配、零 OS/libc 依赖，要求 Lin `>=0.22.0`。

## 架构设计

采用扁平 `src/` 结构，全部核心源码标记 `@file:NoGC`：

- `src/error.lin`：结构化错误 `RtosError` / `RtosErrorKind`、防回绕 64 位模滴答算术（`TickReached`、`TickRemaining`）以及无分支 O(1) 32 级优先级位图扫描（`LowestPriorityBit`）。
- `src/hal.lin`：零 GC 硬件抽象 DIP 契约（`IrqController`、`SystemClock`、`ContextHook`）及确定性内存模拟实现（`MockIrqController`、`MockSystemClock`、`MockContextHook`）。
- `src/timer.lin`：固定容量无滴答增量时间轮（`TimerWheel`，支持单次与无漂移周期定时器及精确 `NextExpiryDelta` 计算）。
- `src/watchdog.lin`：多通道软件看门狗（`Watchdog`），支持防回绕超时检测并与无滴答唤醒深度集成。
- `src/ipc.lin`：有界静态环形缓冲区邮箱（`RingQueue`、`Message`）及 IPC 槽位结构。
- `src/kernel.lin`：统一 `Kernel` 核心，整合 O(1) 优先级位图调度器（抢占式与协作式、每优先级侵入式就绪队列、同优先级时间片轮转）、支持传递继承与死锁检测的优先级继承互斥锁（PIP）、有界阻塞/超时 IPC（背压消息队列、计数信号量、32 位事件标志组）、无滴答 `IdleStep`/WFI 唤醒计算、定时器与看门狗。

## 核心特性

- **O(1) 优先级位图调度器**：支持 32 级优先级（`0` 最高、`31` 最低），O(1) 位图选取最高优先级任务、同优先级时间片轮转，并同时支持抢占式（`ScheduleMode.Preemptive`）与协作式（`ScheduleMode.Cooperative`）调度。
- **传递优先级继承互斥锁（PIP）**：彻底防止优先级反转，支持嵌套持锁与多跳传递优先级提升、解锁时精确恢复基础优先级及循环死锁检测。
- **无滴答增量时间轮与低功耗 WFI**：针对休眠任务、超时 IPC 等待、单次/周期定时器及看门狗统一采用 64 位防回绕截止时间；`NextWakeupDelta` 与 `IdleStep` 在进入 `WaitForInterrupt` 前精确编程硬件比较器。
- **有界零堆 IPC 原语**：支持背压阻塞与溢出丢弃计数的静态环形队列、防溢出计数信号量以及 32 位事件标志组（`WaitAny`/`WaitAll` 与可选退出清除 `ClearOnExit`）。
- **软件看门狗**：多通道看门狗直接融入 `AdvanceTime` 与 `NextWakeupDelta`，确保无滴答休眠不会错过任意看门狗截止时刻。

## 使用示例

```toml
[dependencies]
rtos = { pkg = "lin-community/rtos", version = ">=0.1.1" }
```

```lin
import rtos

fun BootRtos() -> I32 ! rtos.RtosError {
	var k = rtos.Kernel.New(rtos.KernelConfig.Preemptive(10u32))
	var irq = rtos.MockIrqController.New()
	var hook = rtos.MockContextHook.New()

	let mtx = try k.CreateMutex()
	let low = try k.SpawnTask(20u8, 10u32, var irq, var hook)
	_ = k.Schedule(var irq, var hook)
	_ = try k.MutexLock(mtx, rtos.WAIT_FOREVER, 0u64, var irq)

	let high = try k.SpawnTask(2u8, 10u32, var irq, var hook)
	_ = k.Schedule(var irq, var hook)
	_ = try k.MutexLock(mtx, rtos.WAIT_FOREVER, 0u64, var irq)
	// `low` 已通过优先级继承提升至优先级 2，优先于中优先级任务运行。
	let next = k.Schedule(var irq, var hook)
	_ = low
	_ = high
	.Ok(next)
}
```

## 基准测试

在 `aarch64-macos`（`Lin 0.22.0-rc.1`）下运行 `lin bench --opt speed --samples 5 --time 200ms .` 实测结果：

| Benchmark | `0.1.0` 基线 | `0.1.1` 优化后 | 加速比 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchRtosScheduleYield` | `37.0 ns` | **`36.2–40.6 ns`** | 持平 | `0 B` | `0` |
| `BenchRtosPriorityInheritance` | `1.4 us` | **`750.4 ns`** | **1.87×** | `0 B` | `0` |
| `BenchRtosTimerWheelAdvance` | `59.1 ns` | **`51.4 ns`** | **1.15×** | `0 B` | `0` |
| `BenchRtosRingQueueSendRecv` | `11.0 ns` | **`11.7 ns`** | 持平 | `0 B` | `0` |

## 跨目标验证

以下 6 个目标均以 `0` 警告通过 `lin check --deny-warnings`：
- `--bare`
- `--bare --target aarch64-none`
- `--bare --target riscv64-none`
- `--target wasm32-wasi`
- `native --include-tests`
- `--target x86_64-linux`

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
