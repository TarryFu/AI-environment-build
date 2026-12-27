# 家宽IP

静态住宅（ISP）IP 由真实宽带运营商分配并托管在高速机房，兼具住宅属性低风控与 IP 长期固定不漂移的优势。日常主要用于降低 **ChatGPT / Claude** 等 AI 平台、海外支付及社媒/跨境账号的封号与人机验证概率。

## 服务商介绍（长效静态 ISP 产品线）

### Webshare

- **定位**：主打按 IP 计费与不限流量的长效静态住宅（Static Residential / ISP）代理服务商。
- **价格与计费**：按 IP 数量月付（年付约 7 折）；共享静态住宅约 `$6/月` 起（20 个 IP，大批量可低至 `$0.23–$0.27/IP`）；独享静态住宅（Dedicated）约 `$2.10/IP` 起（如 20 个约 `$42/月`），以官网实时价格为准。
- **IP 类型与带宽**：AT&T、Sprint、Cox、Lumen 等真实 ISP 静态住宅段，IP 固定不变；支持 **HTTP / SOCKS5**，不限流量（受合理使用政策 FUP 约束）。
- **官网 / 地址**：<https://www.webshare.io>
- **优点**：单 IP 成本低、不限流量，适合长期在线与高频请求；后台支持自助过滤、一键导出凭证与 IP 白名单。
- **缺点**：共享静态池存在多人复用导致风控连坐的可能；独享静态起购门槛偏高，单人仅买 1 个 IP 时不够划算。
- **适用场景 / 结论**：适合需要多 IP 池或大流量长连接的团队/进阶用户；个人仅需 1–2 个独享静态 IP 时建议优先对比按单 IP 起售的商家。

### Cliproxy

- **定位**：支持单 IP 低门槛起购的长效静态住宅（Static Residential / ISP）代理服务商。
- **价格与计费**：按单个 IP 及有效期（7 天 / 30 天 / 90 天）计费，静态 ISP 约 `$1.80–$3.00/IP/月`（如美/英/德约 `$2.00/IP`，日/港约 `$2.40–$2.60/IP`，新加坡约 `$3.00/IP`，部分广播家宽低至 `$1.80/IP`），以官网实时价格为准。
- **IP 类型与带宽**：提供独享原生静态 ISP 住宅 IP（另有更便宜的广播段分类），固定不变且不限流量/带宽；支持 **HTTP / HTTPS / SOCKS5**（账密或 IP 白名单认证）。
- **官网 / 地址**：<https://www.cliproxy.com>
- **优点**：支持单个 IP 灵活按需购买，地区覆盖广；独享固定 + 不限流量对个人 AI 账号防风控性价比高。
- **缺点**：不同地区与「原生 ISP / 广播段」价格和纯净度有差异，下单前需仔细区分标签。
- **适用场景 / 结论**：适合个人用户以较低月成本购入 1–3 个独享静态 ISP IP，专供 ChatGPT / Claude 或海外平台固定落地。

## 长效静态 IP 配置实操教程

- **适用环境 / 前置条件**：已购静态 ISP 代理，本地已有指纹浏览器或可正常连通的前置代理（机场 / 线路 VPS + `Clash Verge Rev` / `V2rayN`）。

1. **购买长效静态住宅 IP**：登录 `Webshare` 或 `Cliproxy` 后台，进入 **Static Residential / 静态住宅 ISP** 选购页面，选择目标国家/地区与周期（个人 AI 账号防风控优先选 **独享 / 原生 ISP**）。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「服务商后台 → 静态住宅 ISP 套餐与地区选择下单界面」（目标路径：`./assets/jiakuan-ip/01-buy-static-isp.png`）
2. **提取代理凭证并快速测试**：在控制台复制静态 IP 凭证（常见格式 `IP:Port:User:Pass` 或 `socks5://user:pass@ip:port`），可用命令行先测基本连通：
   ```bash
   # 替换为实际凭证，切勿明文外传
   curl -x socks5h://<user>:<pass>@<ip>:<port> https://ipinfo.io
   ```
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「后台静态 IP 列表与凭证导出页，务必对完整 IP、端口与账号密码打码」（目标路径：`./assets/jiakuan-ip/02-extract-credentials.png`）
3. **在客户端或指纹浏览器中配置落地**：
   - **指纹浏览器**：新建浏览器环境，代理类型选 `SOCKS5` 或 `HTTP`，依次填入 `IP`、`端口`、`账号`、`密码` 并点击检测代理。
   - **代理客户端链式代理（推荐）**：静态住宅代理国内直连通常延迟较高，推荐在 `Clash Verge Rev`（覆写 `dialer-proxy`）或 `V2rayN`（链式代理）中用机场/线路 VPS 做前置中转、静态 ISP 做最终落地：
   ```yaml
   # Clash / mihomo 链式代理示例（填入覆写配置）
   proxies:
     - name: "Static-ISP-US"
       type: socks5
       server: "<静态IP>"
       port: 1080
       username: "<账号>"
       password: "<密码>"
       dialer-proxy: "机场中转节点名"
   ```
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「代理客户端链式代理配置或指纹浏览器代理填写界面，注意对真实 IP 与密码打码」（目标路径：`./assets/jiakuan-ip/03-chain-or-browser-setup.png`）
4. **验证 IP 纯净度与生效**：走该静态 IP 出口访问 `https://ping0.cc`、`https://ipinfo.io` 或 `https://scamalytics.com`，确认出口 IP 与所购一致、IP 类型显示为 **ISP / Residential** 且欺诈风险评分处于低风险区间。
   > 📷 **[待补截图 | TODO-SCREENSHOT]**：截取「ping0.cc 或 ipinfo.io 检测结果页（展示 ISP 类型与低风控分，注意对完整 IP 打码）」（目标路径：`./assets/jiakuan-ip/04-verify-ip-purity.png`）

### 隐私与防风控提醒

- **严禁泄露凭证**：`IP:Port:User:Pass` 与白名单配置属于高敏信息，严禁提交到公开仓库或在未打码截图中暴露。
- **一号一固定环境**：重要 AI 或海外业务账号尽量固定绑定同一地区与同一静态 IP，避免频繁在机房 IP 与住宅 IP 间反复横跳触发风控。
