# 梯子App

汇总常用桌面端/移动端代理客户端与底层核心内核，重点给出平台适配、优缺点与高频操作流程。

## 客户端横向对比

| 工具 | 核心内核 | 支持平台 | 核心特点 | 结论 |
| :--- | :--- | :--- | :--- | :--- |
| Clash Verge Rev | `mihomo` | Windows / macOS / Linux | Tauri 轻量化，覆写脚本强，社区维护活跃 | 桌面端主力首选 |
| FlClash | `mihomo` | Android / Windows / macOS / Linux | Flutter 跨平台，界面美观无广告，支持 WebDAV 同步 | 移动端首选，适合多端统一 |
| Clash Party | `mihomo` | Windows / macOS / Linux | 原 Mihomo Party，Electron 高颜值，可视化配置丰富 | 偏爱高颜值与图形化配置者推荐 |
| V2rayN | `Xray` / `sing-box` 等 | Windows / Linux / macOS | 老牌全能，多内核自由切换，节点管理直观 | 全面均衡，适合多协议与自建节点 |

## Clash 系列

**总体**：规则分流生态成熟、导入订阅即可上手；部分 Windows 环境下 Tun 模式偶发小 Bug（如虚拟网卡权限或 DNS 冲突），需配合服务模式排查。

### Clash（原版）

已停止更新并删库归档，不再建议使用；日常直接选用下方基于 `mihomo` 内核的客户端即可。

### Clash Verge Rev

- **定位**：原 `Clash Verge` 的社区活跃续作，主流桌面端 `mihomo` 客户端。
- **价格**：开源免费。
- **官网 / 地址**：<https://github.com/clash-verge-rev/clash-verge-rev>
- **优点**：基于 Tauri（Rust）内存占用低；内置脚本/YAML 覆写能力强，方便自定义 AI 分流与链式代理；系统服务与 Tun 模式迭代快。
- **缺点**：仅支持桌面端（Windows / macOS / Linux），无移动端版本。
- **适用场景 / 结论**：Windows / macOS / Linux 桌面端主力首选，兼顾轻量与进阶定制。

### FlClash

- **定位**：基于 Flutter 构建的跨平台 `mihomo` 客户端，主打移动端与多端一致体验。
- **价格**：开源免费（GPL-3.0，无广告）。
- **官网 / 地址**：<https://github.com/concord-net/FlClash>（原 `chen08209/FlClash`）
- **优点**：移动端体验出色，Material You 界面好看、操作便捷；一套软件同时覆盖 Android 与三大桌面端，支持 WebDAV 备份配置。
- **缺点**：桌面端进阶脚本覆写生态略逊于 `Clash Verge Rev`。
- **适用场景 / 结论**：Android 手机端首选，也适合追求多设备统一体验的用户。

### Clash Party

- **定位**：原 `Mihomo Party` 改名而来，基于 Electron 的高颜值桌面端 `mihomo` 客户端。
- **价格**：开源免费。
- **官网 / 地址**：<https://github.com/mihomo-party-org/clash-party>
- **优点**：UI 现代化、主题可定制性强；将大量 `mihomo` 进阶配置（DNS、覆写、子规则、内核切换）做成直观图形界面，新手易上手。
- **缺点**：Electron 框架内存占用略高于 Tauri 类客户端。
- **适用场景 / 结论**：不介意略高内存占用、偏爱精细图形化界面与开箱即用体验的桌面用户推荐。

## V2rayN

**总体**：全面、均衡，既能导入机场订阅，也非常适合管理自建 VPS 节点与多内核协议。

### V2rayN

- **定位**：老牌开源多内核代理客户端，原生支持 `Xray`、`sing-box` 等多种核心。
- **价格**：开源免费。
- **官网 / 地址**：<https://github.com/2dust/v2rayN>
- **优点**：协议兼容性极广（VLESS、VMess、Trojan、Shadowsocks、Hysteria 2 等）；节点列表管理直观，支持按协议灵活指定不同内核与自定义路由。
- **缺点**：界面风格偏传统工具化，初次配置复杂分流规则的学习成本略高于 Clash 系。
- **适用场景 / 结论**：Windows（现已扩展支持 Linux / macOS）下最稳妥的均衡之选，尤其适合同时玩自建 VPS 与多协议节点的用户。

## 相关内核

### mihomo

- **定位**：原 `Clash.Meta` 的社区延续项目，当前 Clash 系列客户端的事实标准内核。
- **官网 / 地址**：<https://github.com/MetaCubeX/mihomo>
- **特点**：完整承接 Clash 规则体系（策略组、故障转移、Fake-IP），并补齐 VLESS-REALITY、Hysteria 2、TUIC 等现代协议。
- **适用场景 / 结论**：配合 `Clash Verge Rev`、`FlClash`、`Clash Party` 使用，适合以机场订阅和规则分流为主的场景。

### sing-box

- **定位**：新一代通用、高性能全协议代理平台内核。
- **官网 / 地址**：<https://github.com/SagerNet/sing-box>
- **特点**：单内核覆盖主流协议（Shadowsocks、VLESS、Trojan、Hysteria 2、TUIC 等），原生 Tun 支持与 DNS 路由效率高，跨平台一致性强。
- **适用场景 / 结论**：适合作为 `V2rayN` 后端内核，或用于自建服务端与全平台统一配置。

### Xray

- **定位**：继承并演进自 V2Ray 的高性能网络代理内核。
- **官网 / 地址**：<https://github.com/XTLS/Xray-core>
- **特点**：主导并深度维护 **VLESS**、**REALITY**、**XTLS-Vision** 等抗审查与低开销传输协议，自建节点生态极成熟。
- **适用场景 / 结论**：自建 VPS 节点（尤其是 VLESS + REALITY）与 `V2rayN` 日常运行的首选内核。

## 核心操作教程

- **适用环境 / 前置条件**：Windows 11 或 macOS，已安装 `Clash Verge Rev`（或 `V2rayN`）并备好订阅链接。

1. **导入订阅配置**：打开 `Clash Verge Rev`，在左侧 **订阅** 页粘贴机场订阅链接并点击 **导入**（`V2rayN` 为顶部 **订阅分组 → 订阅分组设置 → 添加**，随后执行更新订阅）。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「客户端订阅管理页 → 粘贴订阅 URL 并导入成功，注意隐藏订阅链接」（目标路径：`./assets/tizi-app/01-import-profile.png`）
2. **开启系统代理与 Tun 模式**：普通浏览器访问在 **设置** 中打开 **系统代理** 即可；若使用终端 CLI（如 `git`、`curl`、AI 编程工具）或不遵循系统代理的应用，先安装服务模式再开启 **Tun 模式（虚拟网卡）**。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「设置页 → 系统代理与 Tun 模式开关位置及服务模式状态」（目标路径：`./assets/tizi-app/02-proxy-and-tun.png`）
3. **切换规则与全局模式**：进入 **代理** 页，日常保持 **规则（Rule）** 模式实现国内外自动分流；排查规则误判或强制所有流量走指定地区节点时，临时切至 **全局（Global）** 并选中目标节点。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「代理页 → 规则 / 全局 / 直连模式切换栏与节点测速列表」（目标路径：`./assets/tizi-app/03-rule-global-switch.png`）
4. **切换或升级内核**：
   - `Clash Verge Rev`：进入 **设置 → Clash 内核**，按需切换 `mihomo` 稳定版或 Alpha 版并点击更新。
   - `V2rayN`：进入 **设置 → 路由/基础设置**，可为不同协议分别指定 `Xray` 或 `sing-box` 内核，或通过 **检查更新** 单独升级内核。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「设置 → 内核选择与版本切换界面（Clash Verge Rev 或 V2rayN）」（目标路径：`./assets/tizi-app/04-switch-core.png`）
5. **验证生效**：代理页节点延迟返回正常毫秒数，浏览器访问 `https://ipinfo.io` 或终端执行 `curl -I https://www.google.com` 正常返回即配置生效。
