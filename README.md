# rtos

English | [简体中文](README.zh-CN.md)

Zero-GC, 100% safe pure-Lin deterministic RTOS kernel core built for bare-metal (`--bare`, `aarch64-none`, `riscv64-none`), WebAssembly, and hosted simulation environments. Zero heap allocations, zero OS/libc dependencies, requires Lin `>=0.22.0`.

## Architecture

Flat `src/` layout with `@file:NoGC` across all library files:

- `src/error.lin`: Categorized `RtosError` / `RtosErrorKind`, wraparound-safe 64-bit modular tick arithmetic (`TickReached`, `TickRemaining`), and branchless O(1) 32-level priority bitmap scan (`LowestPriorityBit`).
- `src/hal.lin`: Zero-GC hardware DIP traits (`IrqController`, `SystemClock`, `ContextHook`) plus deterministic in-memory mocks (`MockIrqController`, `MockSystemClock`, `MockContextHook`).
- `src/timer.lin`: Fixed-capacity tickless delta timer wheel (`TimerWheel`, one-shot & drift-free periodic timers, exact `NextExpiryDelta`).
- `src/watchdog.lin`: Multi-channel software watchdog (`Watchdog`) with wraparound-safe expiration checks and tickless wakeup integration.
- `src/ipc.lin`: Bounded static ring-buffer mailbox (`RingQueue`, `Message`) and IPC slots.
- `src/kernel.lin`: Unified `Kernel` combining the O(1) priority bitmap scheduler (preemptive & cooperative modes, per-priority intrusive ready queues, round-robin time slicing), transitive Priority Inheritance Protocol (PIP) mutexes with circular-deadlock detection, blocking/timed IPC (queues with backpressure, counting semaphores, 32-bit event flags), tickless `IdleStep` / WFI wakeup computation, timers, and watchdog.

## Features

- **O(1) Priority Bitmap Scheduler**: 32 priority levels (`0` = highest, `31` = lowest) with O(1) ready-queue selection, per-priority intrusive doubly-linked lists, round-robin time-slicing, and both preemptive (`ScheduleMode.Preemptive`) and cooperative (`ScheduleMode.Cooperative`) modes.
- **Transitive Priority Inheritance Mutexes**: Prevents unbounded priority inversion across arbitrary nested and chained mutex ownership graphs, with automatic effective-priority restoration on unlock and circular-deadlock detection.
- **Tickless Delta Timer Wheel & WFI**: Wraparound-safe 64-bit modular deadlines for sleeping tasks, timed IPC waiters, one-shot/periodic software timers, and watchdog channels; `NextWakeupDelta` and `IdleStep` compute the exact next hardware comparator wakeup before `WaitForInterrupt`.
- **Bounded Zero-Heap IPC**: Static ring-buffer message queues with backpressure & overflow drop counters, bounded counting semaphores with overflow checks, and 32-bit event flag groups (`WaitAny`/`WaitAll`, optional `ClearOnExit`).
- **Software Watchdog**: Fixed-capacity multi-channel watchdog integrated directly into `AdvanceTime` and `NextWakeupDelta` so tickless sleep never oversleeps a watchdog deadline.

## Usage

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
	// `low` has now inherited priority 2 and runs ahead of medium-priority tasks.
	let next = k.Schedule(var irq, var hook)
	_ = low
	_ = high
	.Ok(next)
}
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` on `aarch64-macos` (`Lin 0.22.0-rc.1`):

| Benchmark | `0.1.0` Baseline | `0.1.1` Optimized | Speedup | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchRtosScheduleYield` | `37.0 ns` | **`36.2–40.6 ns`** | parity | `0 B` | `0` |
| `BenchRtosPriorityInheritance` | `1.4 us` | **`750.4 ns`** | **1.87×** | `0 B` | `0` |
| `BenchRtosTimerWheelAdvance` | `59.1 ns` | **`51.4 ns`** | **1.15×** | `0 B` | `0` |
| `BenchRtosRingQueueSendRecv` | `11.0 ns` | **`11.7 ns`** | parity | `0 B` | `0` |

## Cross-Target Verification

Passes `lin check --deny-warnings` (`0` warnings) across all 6 targets:
- `--bare`
- `--bare --target aarch64-none`
- `--bare --target riscv64-none`
- `--target wasm32-wasi`
- `native --include-tests`
- `--target x86_64-linux`

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
