# ParagraphPen → ImmersiveAiPen 迁移背景

把独立原型 `ParagraphPen`（.NET 8 WPF）中"**双指长按屏幕 → 自动框选段落/图片 + 半透明高亮**"功能迁移进原项目 `immersiveai_pen`（.NET 9 WinUI 3 联想设备应用），以最小改动融入，下周与原作者讨论后统一维护。

## 两个项目路径

| 角色 | 路径 |
|---|---|
| 迁入目标（原项目） | `C:\light\data\work\immer\immersiveAI_Pen\immersiveai_pen\ImmsersiveAiPen\ImmsersiveAiPen` |
| 迁出源码（WPF 原型） | `C:\light\data\work\immer\ParagraphPen\ParagraphPen` |

## 两项关键技术决策

1. **高亮覆盖层用纯 Win32 实现**（不用 WPF Window 也不用 WinUI 3 Window）
   - `CreateWindowEx` + `WS_EX_LAYERED|TRANSPARENT|TOOLWINDOW|NOACTIVATE|TOPMOST`
   - `UpdateLayeredWindow` + GDI per-pixel alpha 位图绘制圆角矩形

2. **UIA 接口差异通过加引用解决**（不改现有 COM tlbimp 版 UIAHelper）
   - csproj 追加 `<FrameworkReference Include="Microsoft.WindowsDesktop.App" />`
   - ParagraphPen 里的 `System.Windows.Automation` 代码零改动搬过来

## 不能改动的文件

- `KeyFunction/HID/HidStylusGestureServices.cs`（原作者笔驱动）
- `KeyFunction/HID/HIDInterface.base.cs` / `HIDInterface.Pen.cs`
- `ToolHelper/OCRHelper.cs`（只能 partial 扩展）
- `ToolHelper/UIAHelper.cs`（COM UIA，保留）
- 所有 `UI/Views/*.xaml.cs`
