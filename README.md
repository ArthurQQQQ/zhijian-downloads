# 纸间 · Zhijian

纸间是一款 Mac 便签工作台。把待办、例行事项和项目放进同一张自由画布，随时切换日历或清单，安排推进日期与截止日，记录完成情况和时间投入。

## 下载与安装

[下载纸间（Beta）](https://github.com/ArthurQQQQ/zhijian-downloads/releases)

当前版本适用于 Apple 芯片的 Mac（M 系列），系统要求 macOS 13 或更新版本，以及 Python 3.9 或更新版本。

1. 打开下载页，从版本的 Assets 中下载 ZIP 安装包。
2. 如果 Mac 尚未安装所需的 Python，请从 [Python 官网](https://www.python.org/downloads/macos/) 安装。在终端运行 `python3 --version` 可查看版本。如使用 python.org 安装包，可运行随附的 `Install Certificates.command` 配置 Google 等 HTTPS 连接所需的证书。
3. 解压 ZIP，将「纸间.app」拖到「应用程序」文件夹，再打开纸间。
4. 当前 Beta 尚未通过 Apple 公证。初次打开可能被 macOS 拦截。确认安装包来自上述下载页后，尝试打开纸间，再到「系统设置」→「隐私与安全性」中选择「仍要打开」。受管理的 Mac 可能不允许此操作。[Apple 安全打开应用说明](https://support.apple.com/zh-cn/102445)

可在 ZIP 所在文件夹用 `shasum -a 256 文件名.zip` 核对下载文件与发布页的 SHA-256 校验值。

## 开始使用

- 在录入框输入任务，或粘贴多行清单。每行创建一张便签。
- 使用 Today 画布按日安排、分组和勾选任务，也可以切换日历或清单。
- 纸间可独立使用，待办数据库保存在当前 Mac 的用户目录。

## 可选连接

### 日历

- **Mac 系统日历**。在「日历连接」打开 Mac 系统日历设置并授权，选择自己拥有写入权限的日历。可复用 Mac 系统设置里的 iCloud、Google 等日历账号。
- **Google Calendar**。如果希望纸间直接连接 Google，请在自己的 [Google Cloud Console](https://console.cloud.google.com/auth/clients) 中启用 Google Calendar API，创建桌面应用 OAuth 客户端并下载 JSON。在纸间的「日历连接」点击「Google 登录」，按提示选择 JSON，再通过浏览器登录自己的 Google 账号。外部测试模式需把该账号加入测试用户列表。Google 的应用发布状态及授权有效期取决于用户的项目配置。
- **Notion Calendar**。需要自行建立 Notion 连接及符合纸间同步要求的数据源，并在纸间配置相关信息。

Notion 数据源属性需包含 `Name`（标题）、`Sticky ID`（文本）、`Work window` 和 `Due`（日期）、`Category`（文本）、`Points`（数字）、`Done`（复选框）。

### Codex 智能计划

AI 安排可以使用当前 Mac 已安装的 Codex CLI，包括 ChatGPT 桌面版随附的 CLI。按 [Codex CLI 官方安装说明](https://developers.openai.com/codex/cli/) 安装 Codex 并使用自己的账户登录，然后在纸间的「从哪开始」中选择「AI 安排」。可用性取决于 Codex 的安装、登录及账户额度。

如果希望在自己发起的本地 Codex 对话里直接读写纸间便签，可在安装纸间和 Codex CLI 后，于终端运行：

```sh
codex mcp add zhijian -- "$(command -v python3)" -B "/Applications/纸间.app/Contents/Resources/Board/codex_bridge.py"
```

如纸间安装在其他文件夹，请相应调整命令中的 `.app` 路径。若终端中没有独立的 `codex` 命令，可安装官方 CLI，或在 ChatGPT 桌面版安装于「应用程序」时把命令开头的 `codex` 替换为 `/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex`。使用 `codex mcp list` 检查注册结果，再开启一个新的本地 Codex 对话。MCP 工具可读写本机纸间数据库，请仅在信任的本地 Codex 环境中启用。可用 `codex mcp remove zhijian` 移除该配置。[Codex MCP 官方说明](https://developers.openai.com/codex/mcp/)

## 反馈与隐私

当前为测试版。欢迎在本仓库的 Issues 提交问题，可附纸间版本、macOS 版本、Python 版本和已脱敏的错误描述。请勿提交个人任务、数据库、OAuth JSON、令牌或完整账户日志。

[查看隐私与本地数据说明](PRIVACY.md)
