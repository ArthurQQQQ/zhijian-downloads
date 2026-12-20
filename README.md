# 纸间 · Zhijian

纸间是一款 Mac 本机便签工作台。用自由画布、日历和清单安排待办、例行事项和项目，记录每日完成情况及时间投入。

## 下载与安装

[下载纸间（Beta）](https://github.com/ArthurQQQQ/zhijian-downloads/releases)

适用于 Apple 芯片 Mac（M 系列），macOS 13 或更新版本。安装包包含 Python 和 Codex CLI，无需单独安装运行环境。

1. 在版本的 Assets 下载 ZIP，解压后将「纸间.app」拖到「应用程序」。
2. 打开纸间即可使用基础工作台，无需注册账号。
3. 当前 Beta 尚未通过 Apple 公证。若初次打开被 macOS 拦截，确认安装包来自上述下载页后，在「系统设置」→「隐私与安全性」中选择「仍要打开」。受管理的 Mac 可能不允许此操作。[Apple 安全打开应用说明](https://support.apple.com/zh-cn/102445)

可用 `shasum -a 256 文件名.zip` 与发布页 SHA-256 校验值比对。

## 连接自己的账号

- **Google Calendar** — 在「日历连接」中点「Google 登录」，在 Google 官方浏览器授权页选择自己的账号，授权后首次同步便签时自动创建纸间专用日历，仅使用 Google 非敏感权限。已有自有 Google OAuth 客户端的用户可保留原连接，或退出后在高级连接设置切换到纸间默认配置。
- **Mac 系统日历** — 在 Mac 系统设置登录 Google、iCloud 等账户，在纸间授权并选择可写日历。
- **Codex 智能计划** — 打开「从哪开始」，点「登录 Codex」，按 OpenAI 官方流程授权。已有 ChatGPT 登录可以复用。计划使用自己的账户额度，自动安排默认关闭。

### 在本地 Codex 对话中使用纸间

如果需要让自己的 Codex 对话读取或编辑便签，在「从哪开始」中点「在 Codex 对话中启用纸间」，再打开新的本地 Codex 对话。已有同名配置会保留。如有需要也可在终端手动注册：

```sh
resources="/Applications/纸间.app/Contents/Resources"
"$resources/Codex/bin/codex" mcp add zhijian -- \
  "$resources/Python/bin/python3" -E -s -B "$resources/Board/codex_bridge.py"
```

如纸间安装在其他文件夹，请相应调整路径。已有同名 MCP 配置可继续使用。使用 `"$resources/Codex/bin/codex" mcp list` 核对，打开新的本地 Codex 对话后可使用这些工具。 [Codex MCP 官方说明](https://developers.openai.com/codex/mcp/)

## 隐私与反馈

[隐私政策](https://arthurqqqq.github.io/zhijian-downloads/privacy.html) · [提交反馈](https://github.com/ArthurQQQQ/zhijian-downloads/issues)

请勿在公开反馈中附带个人便签、数据库、授权令牌、OAuth 配置或完整账户日志。

安装包含 CPython、Astral Python Build Standalone、Mozilla CA 证书集（Certifi）与 OpenAI Codex CLI；相关许可证与来源随安装包提供。
