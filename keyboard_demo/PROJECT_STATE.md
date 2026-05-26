# keyboard_demo 项目状态

**概述**：keyboard_demo — .NET 9 Windows 控制台应用。单指在触屏上画 ~90° 弧，检测后在最近屏幕角落显示半透明键盘预览矩形（蓝色，70%不透明，3秒自动关闭）。

**路径**：`C:\light\data\work\keyboard_demo\`

**硬件**：双屏，上下屏均可触摸。
- 开发机：200% DPI，物理分辨率 2880×1800，逻辑 1440×900。PerMonitorV2 后 displayRect 为物理像素：上屏 (0,0,2880,1800)，下屏 (0,1800,2880,1800)。
- 同事机：100% DPI，物理=逻辑=1440×900，displayRect (0,0,1440,900)。

## 文件结构

```
KeyboardDemo.csproj            net9.0-windows10.0.26100.0, x64, AllowUnsafeBlocks
NativeMethods.txt              CsWin32 生成 Win32 P/Invoke
KeyFunction/HID/
    HidTouchListener.cs        从 ImmersiveAiPen 复制
    TouchGestureEventArgs.cs   TouchContact + TouchFrameEventArgs
    ThumbArcDetector.cs        单指圆弧状态机
    ThumbArcEventArgs.cs       手势结果数据（值元组坐标）
Program.cs                     订阅 ArcGestureDetected 打印结果
```

## Phase 进度

| Phase | 内容 | 状态 |
|---|---|---|
| 1 | HID 触摸基础（接收触点坐标） | ✅ 验证通过 |
| 2 | 单指轨迹采集 + 幽灵触点过滤 | ✅ 验证通过 |
| 3 | 3点外接圆拟合 + P80验证 + 弧度/单调性检验 → ArcGestureDetected 事件 | ✅ Phase 3 改动验证通过 |
| 4 | KeyboardService.cs（接键盘方接口） | ❌ 未开始，等键盘方 API 文档 |

## ThumbArcDetector 关键常量

| 常量 | 值 | 说明 |
|---|---|---|
| MinArcDeg | 30° | 弧度下限 |
| MaxArcDeg | 150° | 弧度上限 |
| MaxFitErrorRatio | 0.35 | P80 误差上限 |
| GestureEdgeZone | 0.25 | 起点距屏幕边缘 25% 内才触发 |
| BigJumpPx | 400 | 立即触发（兼容下屏幽灵坐标） |

## 关键修复（Phase 3）

- **DPI 修复**：PerMonitorV2 感知，物理像素统一
- **幽灵触点过滤修复**：改为时间驱动（静止 > GhostStillMs=300ms 判幽灵），修复双屏互相清零问题
- **键盘矩形跨屏修复**：fvX/fvY 后加 Math.Clamp 边界夹紧
- **热键改为 Ctrl+Alt+E**
- **注册表路径**：`HKCU\Software\KeyboardDemo\KeyboardGesture`，值 X/Y/Width/Height（DWord，逻辑像素）

## 待办

- [TODO] 同事机器验证 Phase 3 改动效果
- [TODO] 验证下屏弧线手势（BigJumpPx / Watchdog）
- [TODO] Phase 4 等待键盘厂商 API 文档
