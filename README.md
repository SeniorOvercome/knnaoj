> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <img src="jte/logo.svg" alt="JTE Logo" width="260" />
</p>

<h1 align="center">JTE — Connected-Vehicle Ministry-Standard Protocol Engine</h1>

<p align="center">
  <strong>Up and running with one command · 100,000 devices connected · Full 808/1078 stack, open source · MLPS 2.0 + national cryptography built in</strong>
</p>

<p align="center">
  <a href="https://github.com/suoten/JTEngine/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue.svg" alt="License"></a>
  <a href="https://github.com/suoten/JTEngine/releases"><img src="https://img.shields.io/github/v/release/suoten/jt-engine?color=green" alt="Release"></a>
  <img src="https://img.shields.io/badge/Go-1.22%2B-00ADD8?logo=go" alt="Go">
  <a href="https://github.com/suoten/JTEngine/pkgs/container/jt-engine"><img src="https://img.shields.io/badge/Docker-ghcr.io%2Fsuoten%2Fjt--engine-2496ED?logo=docker&logoColor=white" alt="Docker"></a>
  <a href="https://github.com/suoten/JTEngine/stargazers"><img src="https://img.shields.io/github/stars/suoten/JTEngine?style=social" alt="Stars"></a>
</p>

<p align="center">
  <strong>简体中文</strong> | <a href="README_EN.md">English</a>
</p>

<p align="center">
  <a href="#-60-秒跑起来无需-go-环境">60-second setup</a> •
  <a href="#-为什么选择-jte">Why JTE</a> •
  <a href="#-功能一览">Feature overview</a> •
  <a href="#-六种部署方式总有一款适合你">Deployment options</a> •
  <a href="#-免费版-vs-付费模块">Free vs. paid</a> •
  <a href="#-文档导航">Docs</a> •
  <a href="https://www.jtengine.cn">Website</a>
</p>

---

> 🎯 **Don't know Go? No programming background at all? That's fine.**
> The "60-second setup" section below is written for complete beginners: no compiling, no environment setup — copy and paste a few commands and your connected-vehicle platform is live.

---

## 🚀 60-second setup (no Go environment required)

### Option ⓪: One-click install script (best for beginners; retries against a China-friendly mirror if the pull fails)

**Windows**: download `install-jte.bat` and `install-jte.ps1` from the repo into the same folder, then double-click `install-jte.bat`.
(Prerequisite: [Docker Desktop](https://www.docker.com/products/docker-desktop/) is installed; if Docker is missing, the script walks you through installing it.)

**Linux** (one command — installs Docker, configures a mirror, and starts the service):

```bash
curl -fsSL https://gitee.com/suoten/jt-engine/raw/master/install-jte.sh | sudo bash
```

Step-by-step walkthrough with screenshots 👉 [Beginner install guide](QUICK-INSTALL.md)

### Option ①: One Docker command (image is published and verified pullable via China accelerators)

```bash
docker run -d --name jte \
  -p 7611:7611 -p 8080:8080 \
  -e JTE_STORAGE_TYPE=sqlite \
  -v jte-data:/app/data \
  --restart unless-stopped \
  suoten/jt-engine:stable
```

SQLite persistence: data lives in the `jte-data` volume, so it survives upgrades and restarts. Outside mainland China you can also use `ghcr.io/suoten/jt-engine:stable`.

> 🐧 Note for networks in mainland China: a working Docker registry accelerator is required (Alibaba Cloud, DaoCloud, and others all work — this image has been verified pullable through them);
> if a particular accelerator rejects it, try another such as `https://docker.m.daocloud.io`.

Prefer not to type commands? Use the slim compose file instead (same result, easier to maintain as multi-line config):

```bash
git clone https://gitee.com/suoten/jt-engine.git   # Gitee from mainland China; GitHub works elsewhere
cd jt-engine/jte
docker compose -f docker-compose.lite.yml up -d
```

| What you want to do | Address / command |
|-----------|------------|
| Open the admin console | Visit `http://localhost:8080` in your browser |
| Log in (default account — change the password after logging in) | `admin` / `admin123` |
| Check that the service is healthy | `curl http://localhost:8080/healthz` |
| Connect an in-vehicle terminal | Set the terminal's "platform IP" to `your-server-IP:7611` (TCP) |
| View logs / upgrade | `docker logs -f jte` / `git pull` again, then `up -d --build` |

✅ You now have a running platform that accepts JT/T 808 terminals, shows live positions, and shows alarms (for the full stack including video and time-series storage, see Option ③).

### Option ②: Download a prebuilt binary (nothing to install — works on Mac, Linux, and Windows)

Grab the archive for your OS from the Releases page (Gitee recommended from mainland China, no VPN needed):
[Gitee Releases](https://gitee.com/suoten/jt-engine/releases) ｜ [GitHub Releases](https://github.com/suoten/JTEngine/releases)

| OS | File to download (version number per the page) |
|------|---------|
| Mac (Apple M-series; `uname -m` in the terminal shows arm64) | `jte-x.x.x-darwin-arm64.zip` |
| Mac (Intel; `uname -m` shows x86_64) | `jte-x.x.x-darwin-amd64.zip` |
| Linux server (x86) | `jte-x.x.x-linux-amd64.zip` |
| Linux server (ARM, e.g. Kunpeng/Raspberry Pi) | `jte-x.x.x-linux-arm64.zip` |
| Windows | `jte-x.x.x-windows-amd64.zip` |

Unzip and start with 3 commands (Mac/Linux):

```bash
chmod +x jte
./jte serve
# Open http://localhost:8080 in your browser
```
> 💡 二进制内嵌了 Vue3 前端和默认配置，**单文件即可运行**，不需要数据库、不需要前端构建。
> 默认内存存储（重启数据清零，适合体验功能；要持久化请用方式 ① 的 Docker 精简版）。
> 二进制为开源核心（808/1078），付费协议模块后续通过 `jte module install` 按需安装。

### 方式 ③：docker-compose 生产全家桶（MySQL + TDengine + Redis + MinIO + 视频）

```bash
git clone https://gitee.com/suoten/jt-engine.git
cd jt-engine/jte
docker compose up -d
```

一条命令拉起完整生产栈：JTE 引擎 + MySQL + TDengine 时序库 + Redis + MinIO 对象存储 + ZLMediaKit 视频服务。

> ⚠️ **国内网络注意**：全家桶需要拉取 minio、tdengine、zlmediakit 等**第三方组织镜像**，
> 目前所有免费加速器（包括阿里云个人加速器）都拒绝代理这类镜像（403 Forbidden），
> 换任何加速源都绕不开。海外网络或代理环境可正常拉取；国内环境请先用方式 ① 精简版，
> 或等待官方预构建镜像发布（发布后此问题一并解决）。

### 方式 ④：宝塔面板（纯图形界面，适合零基础服务器用户）

跟着截图级教程点鼠标即可：[宝塔面板部署完整教程](BT-PANEL-DEPLOY.md)

### 方式 ⑤：源码编译（开发者）

```bash
cd jte && make build-binary && ./bin/jte serve --config configs/jte.yaml
```

---

## 💡 为什么选择 JTE？

| 你的痛点 | JTE 的答案 |
|---------|-----------|
| 部标协议复杂，自研要半年 | 开箱即用，808/1078 开源，全协议模块按需解锁 |
| 设备一多就卡死 | 单机 10 万连接实测，TDengine 千万点/秒写入 |
| 等保 2.0 测评过不了 | 三权分立 + 国密 SM2/SM3/SM4 + 链式防篡改审计日志，开箱合规 |
| 报警太多看不过来 | AI 报警过滤 + 自然语言查询："查一下今天超速的车辆"（付费模块） |
| 国产化替代要求 | 达梦/金仓/高斯数据库 + 麒麟/统信 OS + 国密 SSL，全栈信创 |
| 怕被 SaaS 绑架 | 私有化部署，数据全在你自己机房 |

---

## ✨ 功能一览

```mermaid
graph LR
  A[车载终端<br/>JT/T 808] -->|TCP/UDP| B(JTE 引擎)
  C[视频终端<br/>JT/T 1078] -->|RTP| B
  B --> D[(MySQL<br/>关系数据)]
  B --> E[(TDengine<br/>时序轨迹)]
  B --> F[(Redis<br/>缓存)]
  B --> G[(MinIO<br/>轨迹归档)]
  B --> H[Vue3 仪表盘<br/>实时监控大屏]
  B --> I[付费模块<br/>809/905/1045/AI/集群...]
```

- 🚛 **JT/T 808-2019 全量**：注册/鉴权/心跳/位置/报警/指令下发/区域路线/多媒体/分包重组/SeqNum 去重
- 🎥 **JT/T 1078-2022 音视频**：实时视频/历史回放/远程下载/云台控制/RTP over TCP+UDP/双码流切换/SRTP 加密
- 🖥️ **开箱即用的管理后台**：实时监控大屏、地图轨迹、设备/车辆/驾驶员管理、报警中心、指令下发、报表统计（Vue3 + Element Plus，中英文切换）
- 🔐 **企业级安全**：JWT 双 Token 轮换、RBAC 权限、数据脱敏、SQL 注入/XSS/CSRF 防护、登录防爆破、设备指纹
- 📊 **可观测性**：Prometheus 指标、Grafana 面板、OpenTelemetry 链路追踪、健康检查端点
- 🧩 **插件化架构**：付费模块 `.so` 热插拔，签名防篡改，授权码离线激活（支持政务内网）
- 📦 **归档与回放**：轨迹按日自动归档到 MinIO，实时+归档联合查询，省钱省库

---

## 🆓 免费版 vs 付费模块

### 开源版（本仓库，AGPL-3.0，永久免费）

| 功能 | 说明 |
|------|------|
| JT/T 808-2019 | 终端全生命周期接入 |
| JT/T 1078-2022 | 音视频全链路 |
| 核心引擎 | 网关 / API / 会话管理 / 模块加载框架 / 配置热加载 |
| 存储 | SQLite / MySQL / TDengine / Redis / MinIO + 离线归档 |
| 安全 | 国密 SM2/SM3/SM4 + 等保 2.0 合规套件 |
| 前端 | Vue3 完整仪表盘（中英文） |
| License 框架 | 授权码激活/绑定/试用框架（开源可见，放心审计） |

### 付费模块（[官网](https://www.jtengine.cn) 获取，30 天免费试用）

| 模块 | 价格 | 说明 |
|------|------|------|
| module-protocol-809 | ¥3,800/年 | JT/T 809-2019 平台级联（主从链路/指数退避重连/视频协商） |
| module-protocol-905 | ¥2,800/年 | JT/T 905-2014 出租车/网约车（电召调度/计价器/CAN） |
| module-protocol-1045 | ¥2,800/年 | JT/T 1045 主动安全（DSM/ADAS/盲区/胎压） |
| module-protocol-1253 | ¥2,800/年 | JT/T 1253-2019 JSON 版 809 |
| module-protocol-32960 | ¥2,800/年 | GB/T 32960 新能源汽车（电池单体/充电/故障码） |
| module-legacy | ¥3,800/年 + ¥5,000/省 | 旧版协议 + 地方标准（苏/粤/浙/川/陕/沪/京/鲁） |
| module-ai | ¥3,800/年 | AI 智能分析（报警过滤/风险评分/ONNX 推理） |
| module-ai-nlp | ¥2,800/年 | AI 自然语言（RAG/NL2SQL/AI 报表/协议调试） |
| module-cluster | ¥6,800/年 | 集群部署（蓝绿/滚动升级/多节点） |
| module-crypto | ¥3,800/年 | 国密加密增强（SM4-GCM/国密 SSL/TLCP） |
| module-security-audit | ¥2,800/年 | 等保 2.0 合规审计报告 |
| module-monitor | ¥2,800/年 | 监控告警（短信/邮件/Webhook/钉钉/企微） |
| module-storage | ¥4,800~88,800/年 | 四层存储增强（TDengine ws/Stmt2/TMQ） |
| module-fleet | ¥4,800/年 | 车队运营管理 |
| module-tts | ¥1,800/年 | TTS 语音播报 |
| module-loadtest | ¥1,800/年 | 压测工具（10 万连接） |
| module-adapter | ¥2,800/年 | 终端厂商适配 |

> 💎 **30 秒购买体验**：管理后台里灰显模块 → 点「购买解锁」→ 扫码支付 → 自动发码、自动下载、自动激活，全程不离开后台。离线环境也支持官网买码、手动粘贴激活。

---

## 🛠️ 六种部署方式，总有一款适合你

| 方式 | 适合人群 | 难度 | 教程 |
|------|---------|------|------|
| 预编译二进制 | 零基础、不想装 Docker（含 macOS） | ⭐ | 本文上方「方式 ②」 |
| Docker 精简版 | 快速体验 / 小型部署（**当前推荐**） | ⭐ | 本文上方「方式 ①」 |
| 一键安装脚本 | 零基础（预构建镜像发布后开放） | 零操作 | [QUICK-INSTALL.md](QUICK-INSTALL.md) |
| Docker Compose 全家桶 | 生产部署 | ⭐⭐ | [DEPLOYMENT.md](DEPLOYMENT.md) |
| 宝塔面板 | 零基础、喜欢图形界面 | ⭐⭐ | [BT-PANEL-DEPLOY.md](BT-PANEL-DEPLOY.md)（截图级教程） |
| 源码编译 / K8s | 开发者、大规模集群 | ⭐⭐⭐ | [DEPLOYMENT.md](DEPLOYMENT.md) |

> ✅ 上线前请对照 [生产配置核对清单](CONFIG_CHECKLIST.md) 逐项打勾。
> 🔑 激活授权码、安装付费模块请见 [部署激活指南](DEPLOY-ACTIVATION-GUIDE.md)。

---

## 📚 文档导航

| 文档 | 内容 |
|------|------|
| [QUICK-INSTALL.md](QUICK-INSTALL.md) | 小白一键安装指南（Windows 双击 / Linux 一条命令） |
| [DEPLOYMENT.md](DEPLOYMENT.md) | 生产部署完整指南（Docker/K8s/信创） |
| [BT-PANEL-DEPLOY.md](BT-PANEL-DEPLOY.md) | 宝塔面板截图级部署教程（小白友好） |
| [DEPLOY-ACTIVATION-GUIDE.md](DEPLOY-ACTIVATION-GUIDE.md) | 授权激活 + 付费模块安装指南 |
| [CONFIG_CHECKLIST.md](CONFIG_CHECKLIST.md) | 上线前配置核对清单 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 贡献指南 |
| [jte/docs/](jte/docs/) | 协议兼容性、性能报告、运维手册 |
| [官网文档中心](https://www.jtengine.cn/docs) | 在线文档（含 API 文档、模块手册） |

---

## 🏗️ 项目结构

```
jt-engine/                     # 开源仓库根
├── jte/                       # 核心引擎（Go monorepo）
│   ├── cmd/                   # 命令行入口
│   ├── internal/              # API / 网关 / 安全 / 审计 / 模块加载
│   ├── pkg/                   # JT808 / JT1078 协议库、存储抽象
│   ├── web/                   # Vue3 前端（go:embed 内嵌进二进制）
│   ├── configs/               # jte.yaml 配置
│   └── deploy/                # Docker / K8s / 监控部署文件
├── scripts/                   # 验收脚本
├── README.md                  # ← 你在这里（中文版）
├── README_EN.md               # English version
├── DEPLOYMENT.md / BT-PANEL-DEPLOY.md / CONFIG_CHECKLIST.md
└── LICENSE                    # AGPL-3.0
```

## 🧰 技术栈

Go 1.22+ / Gin / Zap / Viper · Vue 3 / Vite / Element Plus / Pinia · TDengine 3.8+（Stmt2）· MySQL / 达梦 / 金仓 / 高斯 · Redis · MinIO · ZLMediaKit · 国密 gmssl

---

## 📜 开源协议

**AGPL-3.0** — 可自由使用、修改、分发；通过网络提供服务也必须开源。企业商用如需闭源，请购买[商业授权](https://www.jtengine.cn/pricing)。

> ⚠️ AGPL 第 13 条网络条款：对外提供基于本软件的服务需开放完整源码，商业授权可免除该义务。

## 🔗 关联项目

- **JT-Simulate** | 部标协议仿真平台 — 与 JTE 网关配套的协议仿真测试工具。
  GitHub：[github.com/suoten/JT-Simulate](https://github.com/suoten/JT-Simulate) ｜ Gitee：[gitee.com/suoten/jt-simulate](https://gitee.com/suoten/jt-simulate)

## 🤝 联系与社区

- 💬 QQ 交流群：**1109976461**（技术交流 · 问题反馈 · 使用答疑）
- 🐛 问题反馈：[GitHub Issues](https://github.com/suoten/JTEngine/issues)
- 🇨🇳 国内镜像：[Gitee](https://gitee.com/suoten/jt-engine)
- 🌐 官网：https://www.jtengine.cn （付费模块 · 技术支持 · 商业授权）
- 🛒 模块商店：https://www.jtengine.cn/store

---

<p align="center">
  如果 JTE 帮到了你，请点一颗 ⭐ Star，这是我们持续开源的最大动力！
</p>


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
