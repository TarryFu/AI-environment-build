# Orca

## 基本介绍

- **定位**：Stably AI 开源的 **多 Agent 编程工作区与编排 IDE**。

- **价格**：**MIT 免费开源**（含移动端）；**BYOS 模式**，直接复用本机已有 Agent 订阅。

- **官网**：<https://orca.dev> | <https://github.com/stablyai/orca>

- **平台 / 模型**：Win / Mac / Linux + iOS / Android；驱动 Claude Code、Codex、Gemini 等 CLI。

- **亮点**：**Git worktree 自动隔离并行**，聚合终端、Diff 审查、内嵌浏览器与远程看管。

- **短板**：**不自带模型额度**，默认 Yolo 权限风险偏高，高频迭代偶有界面变动。

- **结论**：适合 **并行推进多分支、调度多款 CLI Agent** 的中高阶开发者。

---

## 操作教程

<!-- 待补充：后续结合实际操作步骤与截图补充 -->

---

## 相关经验

### 网上使用经验参考

- **新手先关 Yolo 模式**：worktree 只隔离分支不隔离宿主机，建议先在设置切为 **Manual** 审批。

- **划清任务边界防冲突**：并行 Agent 尽量不碰同一模块，避免合并阶段陷入复杂 Diff 冲突。

- **用 WIP commit 替代 stash**：同仓库 worktree 共享一份 `git stash`，勿直接执行 `stash pop`。

- **善用移动端与隐私设置**：长耗时测试可手机端收通知，顺手按需关闭默认匿名遥测。

### 个人使用记录

<!-- 待补充：后续记录个人实际使用感受、工作流搭配与踩坑心得 -->
