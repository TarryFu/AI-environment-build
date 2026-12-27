# Codex

## 基本介绍

- **定位**：OpenAI 官方推出的 AI 编程 Agent 与多任务开发套件，覆盖桌面客户端、开源终端 CLI、Web/Cloud 云端环境及主流 IDE 插件。
- **价格**：随 ChatGPT 套餐捆绑（Free `$0` 仅限桌面端轻量体验；Go `$8/月`；Plus `$20/月` 解锁完整 Web / CLI / 桌面端 / IDE；Pro `$100/$200/$500/月` 面向高频重度任务；Business `$20–$25/人/月`），也支持通过 OpenAI API Key 按 Token 计费（以官网实时为准）。
- **官网 / 仓库**：<https://openai.com/codex/> | <https://github.com/openai/codex>
- **支持平台 / 模型**：Windows / macOS / Linux（桌面端与 CLI）、Web 及 VS Code / Cursor / JetBrains 等插件；调用 OpenAI Codex / GPT 系列编程与推理模型。
- **优点**：官方原生全形态覆盖；CLI（Rust 编写、Apache-2.0 开源）轻量高效；桌面端原生支持多 Agent 与 Git worktree 并行；Plus 订阅性价比高。
- **缺点**：需要国际网络环境；Plus 存在 5 小时滚动与周限额；Windows 桌面端偶发安装路径与网络重连问题。
- **适用场景 / 结论**：已有 ChatGPT Plus / Pro 订阅或主力使用 OpenAI 生态的开发者首选。


## 核心功能速览

- **多形态协同**：支持本地终端 `codex` CLI、桌面指挥中心、IDE 插件与云端 Codex Cloud 无缝衔接。
- **自主编码与执行**：在沙箱或授权模式下自动读写项目文件、运行测试与命令并迭代修复。
- **多任务并行**：桌面端与云端支持基于 Git worktree 或隔离容器同时推进多个开发任务。
- **生态联动**：Plus 及以上套餐支持 GitHub 自动 PR Review 与 Slack 集成。


## 安装与快速上手

- **适用环境 / 前置条件**：Windows 10/11、macOS 或 Linux；已准备可用的国际网络环境，并拥有 ChatGPT 账号（建议 Plus 及以上）或 OpenAI API Key。

1. **安装 Codex CLI**（任选一种方式）：
   ```powershell
   # Windows PowerShell 官方安装脚本
   powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
   ```
   ```bash
   # macOS / Linux 官方安装脚本
   curl -fsSL https://chatgpt.com/codex/install.sh | sh

   # 或通过 npm 全局安装（需已安装 Node.js）
   npm install -g @openai/codex

   # macOS 也可使用 Homebrew
   brew install --cask codex
   ```
2. **启动并登录认证**：进入目标 Git 项目目录，运行 `codex`，按终端提示选择 **Sign in with ChatGPT**（或填入 `OPENAI_API_KEY`）完成授权。
   ```bash
   cd /path/to/your-project
   codex
   ```
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「终端首次运行 `codex` 并选择 ChatGPT 登录或 API Key 认证界面」（目标路径：`./assets/codex/01-cli-login.png`）
3. **下达首个编程任务**：在交互框直接输入需求（如分析目录结构、修复指定报错或补充单元测试），按提示审批文件修改与命令执行。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「Codex CLI 执行代码修改与 Diff 审批确认界面」（目标路径：`./assets/codex/02-cli-task-diff.png`）
4. **桌面端 / Web 入口（可选）**：前往官网下载对应系统的桌面客户端（Windows 建议安装在 `C` 盘），或登录 ChatGPT Web 端进入 **Codex** 面板管理并行云端任务。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「Codex 桌面客户端（或 Web 端）工作区与模型切换界面」（目标路径：`./assets/codex/03-desktop-workspace.png`）
5. **验证生效**：CLI 正常返回模型回复并可读写本地文件，或运行 `codex --version` 输出最新版本号即配置成功。


## 常用技巧 / 注意事项

- **常见排错参考**：Windows 桌面端若出现「有进程无页面」、模型列表不更新或持续 Reconnect，可优先检查是否安装在 `C` 盘、手动升级底层 Codex CLI 及开启代理 Tun 模式，详见 [遇到的问题.md](../Problems/遇到的问题.md)。
- **版本同步更新**：通过 `npm install -g @openai/codex@latest` 或重新执行官方脚本升级 CLI，避免客户端与 CLI 版本不一致导致新模型不可见。
- **隐私与额度管理**：使用 API Key 模式时务必在截图或日志中对 Key 打码；重度长上下文任务建议监控订阅周期限额，避免触发限流。
