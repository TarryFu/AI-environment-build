# DeepSeek Harness

## 基本介绍

- **定位**：DeepSeek AI 官方开源的通用 AI Agent 运行时与开发框架（命令行简称 `dsh`），基于 Cordis 插件化架构将大模型接入文件系统、终端、工具注册表与长周期执行循环。
- **价格**：框架软件完全免费开源（MIT 协议）；实际运行需自行配置 DeepSeek API Key 或其他兼容模型接口，按模型 Token 用量计费（具体费率以各平台官网实时为准）。
- **官网 / 仓库**：<https://github.com/deepseek-ai/deepseek-harness> | 文档：<https://deepseek-harness.github.io/deepseek-harness/>
- **支持平台 / 模型**：Windows / macOS / Linux（需 Node.js `^22.19.0` 或 `>=24.0.0`），提供 `dsh` CLI 与本地 Web UI；默认适配 DeepSeek 系列，亦支持扩展 Anthropic、OpenAI 及本地兼容端点。
- **优点**：「万物皆插件」架构高度可组合；全量只追加日志（Trajectory View）支持会话追溯、分叉与回放；支持把 Claude Code、Codex 等外部工具作为子 Agent 统一编排。
- **缺点**：偏开发者与框架向定位，需自行配置 API Key 与插件生态，开箱即用程度低于一体化图形 IDE。
- **适用场景 / 结论**：适合想低成本调用 DeepSeek API、深度定制 Agent 插件或统一编排异构子 Agent 的开发者。


## 核心功能速览

- **万物皆插件（Cordis 架构）**：模型适配器、工具注册、日志系统乃至 Agent 主循环均以插件形式自由组合与热扩展。
- **可追溯会话轨迹（Trajectory View）**：所有系统提示、推理步骤、工具输出与子 Agent 调度均写入只追加日志，支持搜索、分叉与断点恢复。
- **多形态运行模式**：支持本地 Web UI（默认端口 `3080`）、交互式命令行以及适合 CI/脚本自动化的无头模式（`headless`）。
- **异构子 Agent 协同**：可在 DeepSeek 主导的会话中调用 Claude Code、Codex 等外部 Agent 协作完成子任务。


## 安装与快速上手

- **适用环境 / 前置条件**：已安装 Node.js（`^22.19.0` 或 `>=24.0.0`），并提前准备可用的 DeepSeek API Key（或其他兼容 OpenAI 协议的 API Key）。

1. **零安装快速启动 Web UI**（推荐）：
   ```bash
   npx @deepseek-ai/dsh web
   ```
   浏览器会自动打开本地管理界面 `http://127.0.0.1:3080`（远程 SSH 环境可附加 `--no-open` 参数）。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「浏览器打开 `http://127.0.0.1:3080` 后的 DeepSeek Harness Web UI 首页」（目标路径：`./assets/deepseek-harness/01-web-ui-home.png`）
2. **配置模型与 API Key**：在 Web UI 设置页（或对应 profile 配置文件）中填写模型提供商、Base URL 与 API Key 并保存。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「DeepSeek Harness 模型提供商与 API Key 配置界面（注意打码脱敏）」（目标路径：`./assets/deepseek-harness/02-provider-config.png`）
3. **体验无头模式与插件管理（可选）**：
   ```bash
   # 执行一次性无头任务（适合脚本与 CI）
   dsh --profile headless "run the test suite and fix failing tests"

   # 为指定 profile 安装社区插件
   dsh plugin --profile web add <package-name>

   # 查看当前配置树
   dsh --profile web --dump-config
   ```
4. **验证生效**：在 Web UI 发起一次简单文件读取或对话任务，确认右侧或 **Trajectory View** 正常记录推理与工具调用轨迹即部署完成。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「Trajectory View 会话轨迹与工具调用记录展示界面」（目标路径：`./assets/deepseek-harness/03-trajectory-view.png`）


## 常用技巧 / 注意事项

- **源码构建方式**：如需二次开发插件，可通过 `git clone https://github.com/deepseek-ai/deepseek-harness.git` 后执行 `pnpm install && pnpm run build && pnpm dsh web` 从源码启动。
- **Node.js 版本校验**：启动前先运行 `node -v`，低于 `22.19.0` 可能导致运行或依赖异常。
- **密钥与费用控制**：长周期自主 Agent 循环与服务端检索会持续消耗 API Token，建议在 DeepSeek 控制台设置消费预警，并严禁将含 API Key 的配置文件或截图提交到仓库。
