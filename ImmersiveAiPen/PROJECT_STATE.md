# ImmersiveAiPen 项目状态

**根路径：** `C:\light\data\work\immer\immersiveAI_Pen\immersiveai_pen\ImmersiveAiPen\ImmersiveAiPen\`
> 旧目录 `ImmsersiveAiPen`（双m，拼写错误）已废弃，勿写入。
> 日志路径：`C:\ProgramData\Lenovo\Universal\Logs\ImmersiveAiPen\`

**硬件环境：** 双屏，上屏 Y=0~1800，下屏 Y=1800~3600，虚拟屏 `(0,0,2880,3600)`；每块屏独立 HID 触摸设备。

**开发分支：** `demo_lzp`（最新 commit `8868060`）；**集成分支：** `GEO_DEMO`（本地 commit `f25f764`，1 ahead of `origin/GEO_DEMO`）。

> ⚠️ 本地还有 3 个文件未提交（PPTImageHelper.cs、ParagraphGestureOrchestrator.cs、IMMPenWindow.xaml.cs）

---

## 关键文件速查

| 文件 | 职责 |
|------|------|
| `App.xaml.cs` | 应用入口；ShadowConflictingRuntimes；所有服务实例化与事件订阅；UIA预热 |
| `KeyFunction/HID/HidTouchListener.cs` | HID 原始输入解析；per-screen 坐标映射→虚拟屏全局坐标 |
| `KeyFunction/HID/TwoFingerLongPressDetector.cs` | 双指长按状态机：500ms触发，CancelDistancePx=80，幽灵触点过滤 |
| `KeyFunction/Paragraph/ParagraphGestureOrchestrator.cs` | 调度中心：三路检测策略 + 高亮/语音/Qira 协调 |
| `KeyFunction/Paragraph/UiaTextPatternStrategy.cs` | 策略1：UIA TextPattern，ExpandToEnclosingUnit(Paragraph) |
| `KeyFunction/Paragraph/OcrLineClusterStrategy.cs` | 策略2：PaddleOCR(DetectLinesAsync)→行间距聚类→段落矩形 |
| `KeyFunction/Paragraph/ImageElementStrategy.cs` | 策略3：图片边界检测 |
| `ToolHelper/PPTImageHelper.cs` | PPT 图片定位 + ReplacePicture（删原图+原位插新图） |
| `UI/Controls/HighlightOverlayWindow.cs` | 高亮框：Win32分层窗口，FadeIn/Hold/FadeOut，PinHold机制 |
| `UI/Controls/VoiceOverlayWindow.cs` | 字幕悬浮窗：Win32，60px Segoe UI |
| `UI/Controls/QiraReplyOverlayWindow.xaml/.cs` | Qira 流式回复悬浮框：WinUI3，高度自增长 |

---

## 触发链

```
双指落下 → HidTouchListener → TwoFingerLongPressDetector
  500ms 未超 80px → GestureDetected
    ↓
ParagraphGestureOrchestrator.TriggerAsync(pt1, pt2)
  ① Stop() 旧语音会话
  ② 复用 PrefetchDetection 结果
  ③ Show(rect) + PinHold() → 截图 → 文字提取
  ④ Start(rect, onStopped)
    ↓
策略1 UiaTextPatternStrategy → 失败降级
策略2 OcrLineClusterStrategy → 失败降级
策略3 ImageElementStrategy → 失败→不显示
    ↓
HighlightOverlayWindow.Show(rect) + PinHold()
VoiceCommandService.Start(rect)
  → "去除背景" + Kind==Image → CVModel → PPT 原位替换
  → 其他 → QiraReplyOverlayWindow.Show() + 发送段落文字
```

**UIA 黑名单：** `Photos`、`Acrobat`、`AcroRd32`、`POWERPNT`（走 ImageElementStrategy）

---

## 模块状态

| 模块 | 状态 | 最后更新 |
|---|---|---|
| TwoFingerLongPressDetector | ⚠️ 本地未push | 2026-05-16 |
| HighlightOverlayWindow | ✅ | 2026-04-29 |
| VoiceOverlayWindow（麦克风动画） | ✅ | 2026-05-12 |
| ParagraphGestureOrchestrator | ⚠️ 本地未push | 2026-05-16 |
| PPT去背景 ReplacePicture | ⚠️ 未提交，待验证 | 2026-05-17 |
| OCR/UIA 优化（PaddleOCR切换） | ⚠️ 等同事验证 | 2026-05-08 |
| Qira 集成 QiraReplyOverlayWindow | ⚠️ Phase1-4验证 | 2026-05-09 |
| DLL冲突修复 ShadowConflictingRuntimes | ✅ 勿改 | 2026-04-23 |

---

## 测试结果

| # | 场景 | 状态 |
|---|------|------|
| 0 | 单指滚动后误触高亮 | ✅ |
| 1 | 单一短段落 | ✅ |
| 2 | 长段落（5行+） | ✅ |
| 4 | 跨段落（空行分隔） | ❌ 未解决 |
| 5 | 图文混排 | ❌ 未解决 |
| 7 | Edge 打开 PDF | ✅ |
| 8 | Acrobat 打开 PDF | ❌ OCR不稳定 |
| 9 | 非拉丁文字（俄文等）发送给 Qira | ✅ |
| 10 | PPT图片去背景→CVModel→显示结果 | ✅ Phase1-3 |
| 11 | PPT图片去背景结果写回PPT | ⚠️ 待验证 |

---

## 待办

- **[TODO-4]** 幽灵点误触双指手势：解析 HID Confidence 位（方案A）或按设备过滤（方案B）
- **[TODO-5]** OCR 截图范围改用窗口宽度（当前以手指中心扩展 600px 会截断宽段落）
- **[TODO-10]** 本地 3 文件未提交（ReplacePicture 实现）：等验证后 commit+push
- **[待解决]** #4 跨段落：pt1 TextPattern + MoveEndpointByRange + ExpandToEnclosingUnit
- **[待解决]** #5 图文混排：UIA 结果加 per-monitor 尺寸上限校验

---

## 重要注意事项

- `ShadowConflictingRuntimes()` 注释掉本机必崩（msvcp140/vcruntime140 冲突），**不可删除**
- `nativeDebugging: true` 是调试噪音来源，**不要提交**到 launchSettings.json
- 正确拼写 `ImmersiveAiPen`（单m），旧目录 `ImmsersiveAiPen`（双m）已废弃
