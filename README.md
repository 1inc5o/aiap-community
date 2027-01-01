<div align="center">

# AIAP 2.0 — 自主渗透测试与安全研究平台（社区发行版）

**简体中文** | [**English**](README.en.md)

**纯 Go 单二进制 Elden Agent 引擎 · 多角色黑板协同 · 项目内置仿真取证沙箱 · 全流量 MITM 与防泄露中转 · 跨项目经验记忆库**

![Version](https://img.shields.io/badge/Release-v2.0.1-10B981?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Linux%20amd64%20(Docker)-00ADD8?style=flat-square)
![Engine](https://img.shields.io/badge/Agent%20Engine-Elden%20(Pure%20Go)-F97316?style=flat-square)
![Distribution](https://img.shields.io/badge/Distribution-Offline%20Installer-6366F1?style=flat-square)

> 本仓库为 **AIAP 2.0 官方离线安装包公开分发仓库**（仅发布纯净离线安装包、内置知识库与使用文档，不包含平台源码）。
>
> 👉 [**下载 v2.0.1 完整离线安装包（Releases）**](https://github.com/1inc5o/aiap-community/releases/tag/v2.0.1) ｜ 📖 [**完整用户操作手册（USER_GUIDE.md）**](docs/USER_GUIDE.md)

</div>

---

## 产品概述

**AIAP（Autonomous Intelligent Attack & Assessment Platform）** 是一套面向授权红队评估、SRC 众测、代码审计与二进制逆向场景的**全自主渗透测试平台**。

区别于传统“单对话脚本套壳”型 AI 工具，AIAP 2.0 采用**控制面 + 执行节点 + 纯 Go Elden Worker + 项目内置沙箱**的工程化分布式架构，将自主侦察、漏洞挖掘、独立盲复核、可视化取证、流量治理、防真实 IP 泄露与跨项目经验沉淀整合为一条可观测、可接管、可复现的完整作战闭环。

<p align="center">
  <img src="docs/images/01-dashboard.png" alt="AIAP 2.0 指挥中心" width="96%" />
  <br />
  <em>指挥中心：全局任务态势、14 天产出趋势、模型网关健康度与实时威胁评分</em>
</p>

---

## 核心产品特性

### 1. 纯 Go 单二进制 Elden 引擎与多角色黑板协同
- **零 Python/Node 运行时依赖**：Worker 编译为纯 Go 单二进制（**Elden**），内建 6 态确定性执行循环、`COLD-N` 大输出冷落盘防上下文爆炸、Batch-Epoch 压缩、异步后台任务、Deferred Tools 延迟工具加载、实时 Steering 纠偏收件箱与 Streamable HTTP MCP 客户端。
- **Reasoner / Explorer / Verifier 三角色分工**：
  - **Reasoner（规划者）**：基于有界黑板状态投影与覆盖账本动态拆解优先级 `Intent`，不空转、不重复派发。
  - **Explorer（执行者）**：按需加载知识库技能与历史经验，开展资产测绘、Web/API 渗透、代码审计与二进制逆向，将可核验事实（`Fact`）与漏洞成果（`Finding`）写入项目黑板。
  - **Verifier（独立复核者）**：对每条漏洞独立盲复现与反事实校验，拒绝假阳性，通过沙箱采集可视化证据并给出 `verified / failed / inconclusive` 裁决。

<p align="center">
  <img src="docs/images/02-project-warroom.png" alt="项目作战台与内置沙箱" width="96%" />
  <br />
  <em>项目作战台：作战循环、14 类资产线索与覆盖账本、项目内置沙箱状态及人机协同 Copilot</em>
</p>

### 2. 成果里程碑归并 + 数据驱动证据图 + 独立离线报告
- **根因去重与里程碑视图**：成果页与报告按同类归并漏洞（成果页折叠显示 `+N 处同类归并`；HTML 报告分组展示且保留每一条漏洞的完整复现步骤与证据）；写入时只拒收确定重复项，疑似同源项照常收录并提示 Agent，按 **M3 深度利用与控制 → M2 边界与鉴权突破 → M1 信息暴露与配置缺陷** 聚焦高价值突破口，并支持一键切换全量列表。
- **数据驱动证据渲染（无需手动截 Burp）**：
  - 针对真实流量证据自动绘制 **Burp 风格双栏 Request / Response 数据包图**（支持高亮关键 Payload 与 2× PNG 一键导出）；
  - 命令行验证由沙箱采集 **真实执行的终端截图**（`sandbox-ev cmd` / `run`），不用复现步骤文字拼图；
  - 针对 XSS / 页面可见效果，通过内置沙箱无头 Chromium 拦截 `alert/confirm/prompt` 并叠加验证横幅与红框高亮，一键导出带真实截图的**独立离线 HTML / Markdown / ZIP 渗透测试报告**。

<p align="center">
  <img src="docs/images/03-findings-milestones.png" alt="成果里程碑视图" width="96%" />
  <br />
  <em>成果中心：按 M3/M2/M1 攻击里程碑聚焦核心漏洞，自动归并同类重复项并展示复核通过率</em>
</p>

### 3. 项目内置取证沙箱 + 反 Agent 恶意样本隔离 + 主动登录接管
- **每项目独立沙箱**：承载 Headless Chromium 浏览器取证、终端截图与本地仿真验证服务。
- **一次性样本执行容器**：来自目标的不可信二进制、固件与脚本在无凭证、无宿主挂载、内存盘限额的一次性隔离容器内执行，支持切换网络/用户/跟踪器条件做对照分析。
- **人机协同主动接管（Human-in-the-Loop）**：Worker 遇到 SSO、短信验证码、扫码登录、图形验证码或作用域歧义时主动发出求助；操作员可在内置沙箱浏览器直接完成登录并一键保存会话态回传，或在内置 Copilot 面板介入指挥、派发支线任务。

### 4. 全流量 MITM 采集 + 0-Token 被动外骨骼 + 防真实 IP 泄露中转
- **常开项目级 MITM 网关**：所有 Worker 与沙箱 HTTP(S) 流量无损流式经网关留痕（范围内解密、凭据头脱敏 + HMAC-SHA256 凭据指纹、范围外记录隧道元数据）。
- **0-Token 被动外骨骼（Exoskeleton）**：在网关旁路异步零 Token 扫描隐藏 API、SourceMap、硬编码密钥与只读接口未授权/双身份越权差分。
- **严格作用域 & 流量中转防泄露双保险**：
  - 授权范围支持通配符域名、显式端口（`example.com:8443`）与网段（`10.0.0.0/24`）。
  - 节点内置 `mihomo` 流量中转内核，支持订阅/配置导入、故障自动切节点、**一键实测当前出口公网 IP 与归属地**；开启中转后无论是否开启严格作用域，Docker 模式均自动将 Worker 与沙箱切入无外网路由隔离网，彻底封死 `nmap/nuclei/nc`/原生 socket 绕过代理泄露节点真实 IP。

<p align="center">
  <img src="docs/images/06-egress-relay.png" alt="流量中转与实测出口 IP" width="96%" />
  <br />
  <em>流量中转：内置 mihomo 内核、故障自动切换、强制断网隔离与一键实测出口公网 IP</em>
</p>

### 5. 680+ 条内置高精度指纹库 + 漏洞库 + 93 项开箱知识库 + 跨项目记忆库
- **680+ 条内置高精度指纹库（节点侧统一识别）**：在节点流量落库时按 `host:port` 离线识别一次（零额外发包），覆盖 Web 服务器、API 网关、Java 微服务中间件、政企高频 OA/ERP（致远/泛微/用友/通达/蓝凌/若依/帆软等）、DevOps/云原生、VPN/堡垒机/安全设备、数据库/BI 及 **AI/LLM 基础设施（Ollama/Dify/FastGPT/ComfyUI/vLLM/Ray/One API 等）**，支持图标哈希与非 2xx 页面识别，并兼容导入 EHole / 0x727 Finger / Wappalyzer JSON。
- **PoC 模板库**：支持在线同步 `nuclei-templates` 与离线增量导入，锁定保护自定义模板并自动下发至执行节点。
- **开箱即用 93 项安全知识库**：安装包直接集成 93 项覆盖 Web/API/云原生/容器/CI-CD/移动安全/逆向/代码审计/WAF 绕过的高质量技能包，首次启动自动入库，无需手工逐个上传。
- **信任治理记忆库**：仅将经黑板证据核对通过的实战方法沉淀为可复用经验，按 `redteam / ctf / src / general` 分区隔离，支持版本历史、回滚与开局自动播种。

<table>
  <tr>
    <td width="50%">
      <img src="docs/images/04-vuln-fingerprints.png" alt="漏洞库与289条内置指纹库" />
      <p align="center"><em>漏洞库与全新 289 条高精度内置指纹库</em></p>
    </td>
    <td width="50%">
      <img src="docs/images/05-knowledge-base.png" alt="内置93项渗透知识库" />
      <p align="center"><em>安装包内置 93 项实战安全知识库技能</em></p>
    </td>
  </tr>
</table>

### 6. 内置攻防基础设施与版本治理
- **纯 Go 反连平台（OOB / OAST）**：内置 HTTP / DNS / TCP·LDAP / SMTP 反连监听与控制台一键自测。
- **公共临时邮箱聚合**：自动拉取临时邮箱并提取公网注册/找回密码 OTP 验证码。
- **多模型网关与 Key Pool 故障转移**：支持 Anthropic / OpenAI 兼容协议、流式无损透传、多 Key 冷却轮换与项目级 Token/费用统计。
- **版本管理与在线更新（左侧栏「系统 → 版本管理」）**：
  - **社区版（免费、开箱即用，无需任何 License）**：支持最多 **3 个执行节点**、**单节点并发容量上限 10**，包含全部核心攻防能力。
  - **内部版（仅为前沿功能探索，内测稳定后会同步到社区版师傅们放心使用）**：通过离线 Ed25519 签名 License 解除节点数与单节点容量限制、体验前沿特性；左侧栏「版本管理」同时支持一键检查更新、下载离线升级包并校验 SHA-256。

---

## 系统架构

```mermaid
flowchart LR
    Web["aiap-web<br/>Web 控制台"] -->|HTTPS / SSE| API["aiap-api<br/>REST · 模型网关 · 内嵌 Copilot<br/>漏洞库 · 680+ 条指纹库 · 93 项知识库"]
    API --> PG[(PostgreSQL 17)]
    API -->|gRPC| Disp["aiap-dispatcher<br/>Project / Epoch 调度器<br/>内嵌 Storage gRPC"]
    Disp <-->|gRPC 双向流| Node["aiap-node<br/>SQLite 黑板 · 本地模型代理<br/>MITM 网关 · 外骨骼 · mihomo 中转<br/>记忆库 · OOB / 临时邮箱"]
    Node -->|隔离网 aiap-scope-*| Worker["aiap-worker (Elden)<br/>纯 Go 单二进制自主 Agent"]
    Node -->|隔离网 aiap-scope-*| Sandbox["aiap-sandbox<br/>Chromium 取证 · 登录接管<br/>一次性恶意样本容器"]
    Worker -->|唯一出口 HTTP_PROXY| Node
    Sandbox -->|唯一出口 HTTP_PROXY| Node
    Node -->|mihomo / 直连| Target(("授权目标资产"))
```

---

## 快速安装部署

### 环境要求
- **操作系统**：Linux `x86_64`（`amd64`），推荐 Ubuntu 22.04+ / Debian 12+ / Rocky Linux 9+
- **Docker**：Docker Engine `>= 24.0` + Docker Compose v2 插件
- **硬件建议**：控制面与单执行节点同机部署建议 `>= 8 vCPU`、`>= 16 GB RAM`、`>= 40 GB` 可用磁盘空间

### 下载与一键安装（v2.0.1）

从 [**Releases v2.0.1**](https://github.com/1inc5o/aiap-community/releases/tag/v2.0.1) 下载所有发布文件（安装包已内置控制面镜像、amd64 执行节点包、Elden Worker 镜像、取证沙箱镜像及全部 93 项安全知识库）：

```bash
# 1. 合并分卷并校验 SHA-256 完整性
cat aiap-control-plane-2.0.1-linux-amd64.tar.gz.part* > aiap-control-plane-2.0.1-linux-amd64.tar.gz
sha256sum -c SHA256SUMS-2.0.1.txt

# 2. 解压并运行安装脚本（首次启动自动生成随机密钥、初始化数据库并导入 93 项知识库）
tar -xzf aiap-control-plane-2.0.1-linux-amd64.tar.gz
cd aiap-control-plane-2.0.1-linux-amd64
./bin/install.sh
```

安装完成后，按以下 4 步即可发起首个自主渗透任务（详见 [**完整用户操作手册**](docs/USER_GUIDE.md)）：
1. 浏览器访问 `https://<服务器IP>:8088` 登录控制台（初始账号密码在安装结束日志中打印）。
2. 前往 **「设置 → 网关配置」** 填入您的 LLM API Key（支持 Anthropic / OpenAI 兼容接口）。
3. 前往 **「设置 → 协同 Worker」** 配置 **人机协同（Copilot）对话与支线任务模型**（开启项目右侧人机协同面板前必填）。
4. 前往 **「系统 → 执行节点」** 获取一键节点接入命令，在本机或独立节点服务器上部署执行节点；如需隐藏出口 IP，可前往 **「设置 → 流量中转」** 导入代理配置并点击 **「实测出口 IP」**。

> **📖 推荐阅读**：首次部署与使用请查阅 [**《AIAP 2.0 用户操作手册》**](docs/USER_GUIDE.md)，涵盖模型网关、协同 Worker、执行节点容量、项目授权范围、沙箱登录接管、行为管理、漏洞库/指纹库/知识库/记忆库、版本管理与在线升级，以及常见报错排查。
>
> **独立知识库包说明**：安装包内已默认集成全部 93 项技能并自动导入；Release 中额外提供的 `aiap-knowledge-base-2.0.1.tar.gz` 方便旧版本升级或单独查阅/选择性导入。

---

## 免责声明与合规提示

本项目仅供**获得明确书面授权**的安全评估、红队演练、SRC 漏洞挖掘与安全研究使用。使用本软件时请严格遵守当地法律法规与目标授权范围，严禁用于任何未授权的渗透测试或攻击行为。
