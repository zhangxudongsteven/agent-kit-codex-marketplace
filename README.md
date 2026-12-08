# Agent Kit for Codex Marketplace

供公司员工在 macOS 的 Codex 桌面端安装 Agent Kit。Marketplace 从公共 npm Registry 下载 `@globaloneclick/agent-kit-codex@latest`。

## 安装

本机需安装 Node.js 24、npm 和可在终端运行的 Codex CLI。使用有本仓库访问权限的 GitHub 账号添加 Marketplace。

```sh
codex plugin marketplace add zhangxudongsteven/agent-kit-codex-marketplace
codex plugin add agent-kit-codex@globaloneclick-agent-kit
codex plugin list --json
```

若此前已从其他来源添加同名 Marketplace，先执行 `codex plugin marketplace remove globaloneclick-agent-kit`，再运行上面的命令切换来源。

安装后重启 Codex，从侧栏打开 **GOC Skill Hub**。在此填写自己的 SkillHub Token，如需使用 GOC MCP，再单独保存个人 MCPX Key。

## 本地验证

在本仓库根目录执行 `codex plugin marketplace add .`，再用相同的插件安装命令验证。
