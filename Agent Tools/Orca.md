# Orca

## 基本介绍

- **定位**：Stably AI 开源的多 Agent 编程工作区与编排 IDE（Agent Development Environment），让多款 CLI 编程 Agent 在各自独立的 Git worktree 中并行开发。
- **价格**：桌面端与配套移动端均免费开源（MIT 协议），无席位费与 Token 加价；采用 BYOS（Bring Your Own Subscription）模式，直接复用本机已登录的底层 Agent 订阅或 API Key。
- **官网 / 仓库**：<https://orca.dev> | <https://github.com/stablyai/orca>
- **支持平台 / 模型**：macOS / Windows（x64 / ARM64）/ Linux（AppImage / `.deb` / `.rpm`），并提供 iOS / Android 伴侣 App；支持编排 Claude Code、OpenAI Codex、Gemini CLI、Cursor CLI、OpenCode、GitHub Copilot CLI 等主流 Agent。
- **优点**：每个任务自动隔离独立 Git worktree、终端、Diff 审查与内嵌浏览器；支持多 Agent 并行协调、定时/事件驱动 Bots 与 MCP 集成；支持手机端随时远程看管进度。
- **缺点**：不自带模型额度，需先在本机装好并登录至少一个 CLI Agent；默认开启免审批（Yolo）权限模式，新手需主动留意命令执行风险。
- **适用场景 / 结论**：适合需要同时推进多个 Git 分支、并行调度多款 CLI 编程 Agent 并统一审查 Diff 的中高阶开发者。


## 核心功能速览

- **Git worktree 强隔离并行**：每个工作区对应独立分支与目录，避免多个 Agent 同时改代码导致文件冲突或上下文串扰。
- **一体化控制面板**：在单窗口内聚合结构化 Agent 对话、原生终端、内联代码 Diff 审查与嵌入式浏览器预览。
- **多 Agent 编排与 Bots**：支持按项目挂载自动化 Bot，承接对话、定时任务或外部 Issue 流程，并可跨 Agent 派发子任务。
- **MCP 与移动端联动**：内置 `orca mcp` 一键接入 Claude / Cursor 等工具配置，配套手机 App 支持外出时远程审批与查看输出。


## 安装与快速上手

- **适用环境 / 前置条件**：Windows 10/11、macOS 或 Linux；已安装 `git`，且本机终端已预先安装并登录至少一个 CLI Agent（例如运行 `claude`、`codex` 或 `gemini` 能正常响应）。

1. **下载并安装 Orca**：访问 <https://orca.dev> 或 GitHub Releases 下载对应系统安装包；macOS / Arch Linux 也可通过包管理器安装：
   ```bash
   # macOS (Homebrew)
   brew install --cask stablyai/orca/orca

   # Arch Linux (AUR)
   yay -S stably-orca-bin
   ```
2. **校验底层 CLI 与权限设置**：首次启动后进入 **Settings → Agents**，确认本机已装 Agent 状态正常（若不在系统 `PATH` 中可手动填写可执行文件路径），并按需调整 **Agent Permissions**（安全起见可由默认 Yolo 改为 **Manual**）。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「Orca `Settings → Agents` 页面展示已识别 CLI Agent 与 Agent Permissions 设置项」（目标路径：`./assets/orca/01-agents-and-permissions.png`）
3. **添加仓库并新建 Worktree 任务**：在侧边栏导入本地 Git 仓库，点击新建 Worktree（输入分支或任务名），在 Agent 选择器中选定目标工具（如 Claude Code / Codex / Gemini）发起任务。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「Orca 添加仓库、创建独立 Worktree 并选择 Agent 启动任务的界面」（目标路径：`./assets/orca/02-create-worktree-and-agent.png`）
4. **审查 Diff 与整合分支**：任务执行时可在内置终端和预览面板查看结果，完成后通过内置 Diff 面板逐项审阅变更、提交并合并回主分支。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「Orca 内置代码 Diff 审查与终端分屏联动界面」（目标路径：`./assets/orca/03-diff-review-and-terminal.png`）
5. **验证生效**：新建 Worktree 能正常拉起选定的底层 Agent、完成文件改动并在 Diff 视图中清晰列出变更即配置成功。


## 常用技巧 / 注意事项

- **理解隔离边界**：Git worktree 仅隔离代码分支与工作目录，**不提供宿主机文件系统或网络级沙箱**；对不熟悉的任务建议关闭 Yolo 模式。
- **慎用 `git stash`**：同一仓库下所有 worktree 共享一份 `git stash`，暂存改动建议优先使用临时 WIP commit，避免跨分支 `stash pop` 误恢复。
- **Linux 命令别名**：Linux 下因系统读屏软件可能占用 `orca` 命令名，Orca 的 CLI 入口通常为 `orca-ide`；截图分享前注意隐藏仓库令牌、环境变量与本地路径。
