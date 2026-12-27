# T3 Code

## 基本介绍

- **定位**：Ping Labs（`pingdotgg`）开源的跨设备 AI 编程 Agent 统一控制面（Control Plane），用于在桌面端、浏览器与手机端集中驱动并管理多款编程 Agent。
- **价格**：应用本身 100% 免费开源（MIT 协议），无订阅费、无席位限制、无 Token 加价；采用 BYOS 模式，直接驱动本机已认证的 Agent 订阅或 API Key。
- **官网 / 仓库**：<https://t3.codes> | <https://github.com/pingdotgg/t3code>
- **支持平台 / 模型**：macOS / Windows / Linux 桌面端、本地 Web 客户端及 iOS / Android App；支持 Claude Code、OpenAI Codex、GitHub Copilot、OpenCode、Grok Build、Antigravity 等。
- **优点**：安装极简（支持 `winget` / `brew` / `npx` 免装试用）；支持同一线程中途无缝切换模型或移交其他 Agent；内置 Git worktree、内联 Diff 一键 PR 与多端远程审批。
- **缺点**：定位为轻量控制面而非全功能代码编辑器；仍依赖本机底层 CLI Agent 的账号订阅与对应网络条件。
- **适用场景 / 结论**：适合同时拥有多款 AI 编程订阅、希望在一个简洁界面里跨模型切换并随时用手机远程跟进任务的开发者。


## 核心功能速览

- **线程级多模型接力**：每个任务独立成线程，可在同一对话中途随时切换底层模型或把任务转交给另一款 Agent 继续推进。
- **按线程创建 Git worktree**：新建线程时可一键勾选 **New worktree** 分配独立分支与目录，支持多任务并行不互踩。
- **分级权限控制**：支持按线程灵活选择 **Supervised**（逐项审批）、**Auto-accept edits**（自动写文件）或 **Full access / Auto** 模式。
- **跨设备远程同步**：通过局域网、Tailscale 或 **T3 Connect**，在手机 App 或浏览器上实时查看并审批宿主机上的 Agent 任务。


## 安装与快速上手

- **适用环境 / 前置条件**：Windows 10/11、macOS 或 Linux；建议已安装 `git` 且本机至少配置好一个受支持的 Agent（部分如 Codex / Antigravity 也支持在 T3 Code 界面内直接引导登录）。

1. **安装桌面端或 CLI**（任选一种方式）：
   ```powershell
   # Windows（Winget 或 Scoop）
   winget install T3Tools.T3Code
   # 或 CLI 一键脚本
   irm https://t3.codes/install.ps1 | iex
   ```
   ```bash
   # macOS (Homebrew)
   brew install --cask t3-code

   # macOS / Linux CLI 一键脚本
   curl -fsSL https://t3.codes/install.sh | sh

   # 零安装直接体验（需已安装 Node.js）
   npx t3@latest
   ```
2. **启动并打开项目**：直接运行桌面应用，或在终端启动本地服务并打开界面：
   ```bash
   t3
   # 或直接指定项目目录
   t3 ./my-project
   ```
3. **检查与认证 Providers**：首次进入后在 **Welcome** 页或 **Settings → Providers** 中确认已识别并登录至少一个 Agent（如 Claude Code、Codex、Antigravity 等）。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「T3 Code `Settings → Providers` 页面中各 Agent 认证与就绪状态」（目标路径：`./assets/t3code/01-providers-auth.png`）
4. **新建线程并选择 Worktree / 权限模式**：为项目新建对话线程，按需勾选 **New worktree** 隔离分支，选择合适的权限模式并发送开发需求。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「T3 Code 新建线程时勾选 `New worktree`、选择模型与权限模式的界面」（目标路径：`./assets/t3code/02-new-thread-worktree.png`）
5. **查看 Diff 并提交验证**：任务完成后直接在内联 Diff 视图审查改动，一键执行 Commit / Push 或创建 PR；确认变更正常落盘即上手完成。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「T3 Code 内联 Diff 审查与一键 Commit / PR 操作栏」（目标路径：`./assets/t3code/03-diff-and-git-actions.png`）


## 常用技巧 / 注意事项

- **新手权限建议**：初次对接生产仓库时建议将线程权限保持在 **Supervised**，熟悉任务边界后再切至 **Auto-accept edits** 或 **Full access**。
- **移动端远程看管**：在 iOS App Store 或 Google Play 安装官方 T3 Code App，配合 Tailscale 或 T3 Connect 即可安全远程连接宿主机。
- **凭据安全**：T3 Code 直接调用本机已登录凭据，请勿将环境变量、Provider Token 或个人隐私目录暴露在截图和提交记录中。
