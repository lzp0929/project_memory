# HotkeyReceiver 项目状态

项目位于 `C:\light\data\work\HotkeyReceiver`，单文件 `Program.cs` + `HotkeyReceiver.csproj`，目标框架 `net8.0-windows`。

功能：注册全局热键 **Ctrl+Alt+Q**，在消息循环线程中监听并打印到控制台。

## 已完成的修复

1. **RegisterClassEx failed** — `WNDCLASSEX` 结构体中 `string?`/`string` 字段在 .NET 8 sequential marshal 时指针不正确。修复：将 `lpszMenuName`/`lpszClassName` 改为 `nint`，用 `Marshal.StringToHGlobalUni` 分配非托管内存传入指针。

2. **RegisterHotKey failed err=1409** — 热键已被其他进程占用。修复：加入 Named Mutex `"ImmAiPen_HotkeyReceiver_SingleInstance"` 防止重复实例。

3. **热键最终确定为 Ctrl+Alt+Q** — `VK_Q = 0x51`。（曾改为 E，已改回 Q）

4. **集成文档已输出** — `集成说明.md`，含 C# / Python 子进程管道接入示例。
