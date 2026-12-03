# Codex 在 Windows 上使用 Cua Driver

让 Codex 在需要操作 Windows 应用界面时自动优先调用 Cua Driver，并优先尝试后台操作。

## 配置

1. 按 [Cua Driver 官方快速入门](https://cua.ai/docs/cua-driver/quickstart) 安装 Windows 版。
2. 在 PowerShell 中把驱动注册到 Codex，并检查注册结果。

   ```powershell
   $driver = (Get-Command cua-driver -ErrorAction Stop).Source
   codex mcp add cua-driver -- $driver mcp
   codex mcp get cua-driver
   ```

3. 将本仓库 [AGENTS.md](AGENTS.md) 中的「Windows 电脑操作」段落合并到 Codex 的全局 `AGENTS.md`（通常位于 `$env:USERPROFILE\.codex\AGENTS.md`），然后开启一个新的 Codex 会话。

## 验证

在 Codex 中输入：

> 打开 Windows 计算器，在后台算 17 × 23，然后读取窗口显示的结果。

在一台 Windows 电脑上实测，Codex 发现了 63 个 MCP 工具，从后台计算器窗口读回了 **391**。实际点击期间前台窗口保持不变。测试中，最小化的计算器没有返回可操作控件，恢复窗口时发生过一次焦点变化。后台操作是否可用取决于应用和窗口状态。

更多说明见 [Codex MCP 文档](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) 和 [Cua Driver 平台支持](https://cua.ai/docs/cua-driver/concepts/platform-support)。
