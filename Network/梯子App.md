# 梯子App

整理常用代理客户端与底层内核，聚焦平台适配、优缺点与核心选型。

## 客户端横向对比

| 工具 | 内核 | 平台 | 核心特点 | 结论 |
| :--- | :--- | :--- | :--- | :--- |
| **Clash Verge Rev** | `mihomo` | 桌面全端 | **Tauri 轻量**，覆写强 | **桌面首选** |
| **FlClash** | `mihomo` | 全端含安卓 | **Flutter 高颜值**，无广告 | **移动首选** |
| **Clash Party** | `mihomo` | 桌面全端 | **图形化全**，主题丰富 | 偏好颜值选 |
| **V2rayN** | `Xray`/`sing-box` | 桌面全端 | **多内核全能**，直观 | **全面均衡** |

---

## Clash 系列

**总体**：规则配置方便、上手快；部分系统环境下 **Tun 模式** 偶发小 Bug。

### Clash（原版）

已停止更新并归档，直接选用下方基于 `mihomo` 内核的客户端即可。

---

### Clash Verge Rev

- **定位**：主流桌面端 `mihomo` 客户端，开源免费。

- **官网**：<https://github.com/clash-verge-rev/clash-verge-rev>

- **核心亮点**：**Tauri 内存占用低**，脚本/YAML 覆写与链式代理能力强。

- **最大短板**：仅支持桌面端（Win / macOS / Linux），无移动版。

- **核心结论**：**桌面端主力首选**，轻量且可玩性高。

---

### FlClash

- **定位**：Flutter 跨平台 `mihomo` 客户端，开源免费无广告。

- **官网**：<https://github.com/concord-net/FlClash>

- **核心亮点**：**移动端体验出色、界面好看便捷**，支持 WebDAV 跨端同步。

- **最大短板**：桌面端进阶覆写生态略逊于 `Clash Verge Rev`。

- **核心结论**：**Android 手机端首选**，适合多设备统一体验。

---

### Clash Party

- **定位**：原 `Mihomo Party`，Electron 高颜值桌面 `mihomo` 客户端。

- **官网**：<https://github.com/mihomo-party-org/clash-party>

- **核心亮点**：**UI 现代、主题多**，进阶配置高度图形化，新手友好。

- **最大短板**：Electron 框架内存占用略高。

- **核心结论**：偏爱精细界面与开箱即用的桌面用户推荐。

---

## V2rayN

**总体**：**全面、均衡**，机场订阅与自建多协议节点通吃。

### V2rayN

- **定位**：老牌开源多内核客户端，原生驱动 `Xray` 与 `sing-box`。

- **官网**：<https://github.com/2dust/v2rayN>

- **核心亮点**：**协议兼容极广**，节点管理直观，可按协议切内核。

- **最大短板**：界面偏传统，复杂分流规则上手略高于 Clash 系。

- **核心结论**：**稳妥均衡之选**，特别适合玩自建 VPS 节点。

---

## 相关内核

### mihomo

- **定位**：原 `Clash.Meta`，当前 Clash 系客户端**事实标准内核**。

- **官网**：<https://github.com/MetaCubeX/mihomo>

- **特点**：完整承接 Clash 规则策略组，补齐 VLESS-REALITY / Hysteria 2。

---

### sing-box

- **定位**：新一代通用高性能**全协议代理内核**。

- **官网**：<https://github.com/SagerNet/sing-box>

- **特点**：单内核覆盖主流协议，原生 Tun 与 DNS 路由效率高。

---

### Xray

- **定位**：演进自 V2Ray 的高性能网络代理内核。

- **官网**：<https://github.com/XTLS/Xray-core>

- **特点**：主导维护 **VLESS / REALITY / XTLS-Vision**，自建节点生态最成熟。

---

## 操作教程

<!-- 待补充：后续结合实际操作步骤与截图补充 -->

---

## 相关经验

### 网上使用经验参考

- **系统代理 vs Tun**：仅逛网页用**系统代理**；终端 CLI、AI 工具与游戏需开 **Tun 模式**。

- **Tun 变灰先装服务**：`Clash Verge Rev` 无法开 Tun 时，先安装 **Service 服务模式**。

- **防 DNS 泄露**：内核开启 **Fake-IP + DoH**，同时关闭浏览器自带“安全 DNS”。

- **安卓保活与 IPv6**：国产安卓将 `FlClash` 加电池白名单；节点异常可尝试**关闭 IPv6**。

### 个人使用记录

<!-- 待补充：后续记录个人实际使用感受、测速/风控体验与踩坑心得 -->
