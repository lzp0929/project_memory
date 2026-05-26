# 开发风格约定（keyboard_demo / ImmersiveAiPen 通用）

必须分 phase 实现，每个 phase 验证通过后才进入下一个。不做完整实现后统一调试。

**Why:** 用户明确要求分 phase 验证，和 ImmersiveAiPen 主项目一致的习惯。

**How to apply:** 每个 phase 结束时编译通过 + 打印足够的 log 供设备验证，用户说"可以通过"后再继续。

commit 风格：简短中文 message，禁止加 Co-Authored-By 署名。
