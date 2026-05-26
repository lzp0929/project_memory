# twotwo_demo 项目状态

**路径**：`C:\light\data\work\twotwo_demo`
**目标**：监听触摸屏 HID 原始输入，检测双指双击手势，触发 Ctrl+Alt+E 热键
**技术栈**：C# net9.0-windows10.0.26100.0，CsWin32 0.3.269，AllowUnsafeBlocks，ImplicitUsings

## 项目结构

```
TwoTwoDemo.csproj
NativeMethods.txt          CsWin32 源生成驱动
Program.cs                 入口，CancellationTokenSource 阻塞
Touch\Models.cs            TouchContact, TouchFrameEventArgs
Touch\GhostFilter.cs       幽灵触控过滤（stale-frame + permanentGhosts + birthTick）
Touch\HidTouchListener.cs  WM_INPUT + RIDEV_INPUTSINK，HidP 解析多指
Gesture\TwoFingerDoubleTapDetector.cs  状态机
Input\HotkeySimulator.cs   SendInput 模拟 Ctrl+Alt+E（6 事件）
```

## 硬件特性（已确认）

- 该触摸屏**永远不发送 Down=false**，手指抬起后接触点仍以 Down=true 持续存在
- **抬手后停止发送 HID 帧**（关键！），状态机中任何依赖"等待下一帧"的 age-out 都不可靠
- 落指时有 ~80ms 抖动期，期间 moved 可达 ≥15px（landing jitter）
- 槽位复用：同一 contact ID 被新手指使用时，GhostFilter 通过 moved≥15 重置 birthTick

## 状态机（TwoFingerDoubleTapDetector）

**关键常量**：
- MaxSimultaneousMs=300, MaxTapDurationMs=500, MaxInterTapMs=800
- MaxContactAgeMs=200, DebounceMs=500, GraceMs=400, MinTap1DurationMs=80

**三条触发路径**：
- **path (a)**（主路径）：birthTick 变化 elapsed ≥ 80ms → 直接 Fired（硬件抬手后无帧，age-out 不可靠）
- **path (b)**：id1Gone && id2Gone → Tap1Up → Tap2Down → id1Gone 触发
- **path (c)**：age-out（birth > 0 且 age ≥ 200ms）→ Tap1Up → Tap2Down → id1Gone 触发

## 已解决的根因

1. 落指抖动误判：前 80ms 内的 birthTick 变化更新基准而不触发 path (a)
2. GetBirthTick=0 导致误触 path (c)：加 `birth1>0 && birth2>0` 保护
3. Tap2Down 无帧：path (a) 改为直接 Fired
4. Fired 状态卡死：加 `now - _lastFireTick > DebounceMs` 强制回 Idle
