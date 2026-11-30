<div align="center">

# ChatXterm

**轻量、顺手、自带安全护盾与 AI 助手的新一代全能运维工作台**

[![Release](https://img.shields.io/badge/Version-v0.4.1%20%E5%86%85%E6%B5%8B%E7%89%88-0f766e?style=flat-square)](https://github.com/kalen2482/ChatXterm-Releases/releases/latest)
[![License](https://img.shields.io/badge/%E5%86%85%E6%B5%8B%E7%AD%96%E7%95%A5-%E5%85%A8%E5%8A%9F%E8%83%BD%E5%85%8D%E8%B4%B9%E6%97%A0%E9%99%90%E5%88%B6-2563eb?style=flat-square)](https://github.com/kalen2482/ChatXterm-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0284c7?style=flat-square)](https://github.com/kalen2482/ChatXterm-Releases/releases/latest)
[![Size](https://img.shields.io/badge/%E5%AE%89%E8%A3%85%E5%8C%85-7.1%20MB%20%E6%9E%81%E9%80%9F%E5%AE%89%E8%A3%85-16a34a?style=flat-square)](https://github.com/kalen2482/ChatXterm-Releases/releases/latest)

> 🎉 **当前处于公开内测阶段：现阶段完全不收费，免费版没有任何功能限制，无需注册登录、无广告弹窗、不限主机数量，下载即用！**

**[⬇️ 立即下载最新安装包（Windows 64 位）](https://github.com/kalen2482/ChatXterm-Releases/releases/latest)**

</div>

---

## 为什么选择 ChatXterm？

日常运维经常要在 **SSH 终端 + SFTP 传文件 + 远程桌面（RDP/VNC）+ 监控面板 + 堡垒机 + AI 查命令** 之间反复切窗口？  
ChatXterm 把这些全部装进一个仅 **7 MB** 的原生桌面应用里，打开秒连、内存极省、纯本地优先：

| 痛点场景 | 传统工具 | ChatXterm 体验 |
| :--- | :--- | :--- |
| **安装包与内存** | 动辄 100MB+，开几个标签吃 1GB 内存 | 原生 Go + 系统 WebView，**安装包仅 7MB**，启动丝滑 |
| **传文件与改配置** | 终端、SFTP 分离，改 `/etc` 还要切命令行 `sudo vim` | 左侧 **SFTP 与终端并排联动**，支持 **一键 `sudo` 提权** 与 **内置远端编辑器** |
| **看服务器负载** | 手动敲 `top / df / iftop` 或额外装 Agent | **零远端 Agent**，左侧实时曲线 + 全局多主机监控大盘 |
| **防手滑删库** | 回车一按直接酿成事故 | **离线高危命令拦截**，遇到 `rm -rf /etc` 等极高危操作弹窗二次确认 |
| **AI & MCP 协作** | 复制输出去网页问 AI，还要手动打码隐私 | 终端内置 **AI 命令助手（自动脱敏）**，原生支持 **MCP 一键接入 Cursor / Claude / Codex / Antigravity** |
| **多协议与堡垒机** | SSH、RDP、VNC、JumpServer 各自开一堆软件 | **一软通吃** SSH / SFTP / Telnet / 串口 / 原生 RDP / VNC / JumpServer 资产同步 |

---

## 核心界面一览

### 1. 统一运维工作台：多协议会话 & JumpServer 资产一键同步
支持按分组、收藏、最近会话快速定位主机；原生对接 **JumpServer 堡垒机**，自动同步资产列表，密码不落本机，点一下直连。

![统一运维工作台](./assets/01-workbench.png)

---

### 2. SSH 终端 + SFTP 文件 + 单机实时监控三合一
连接 SSH 时自动在左侧展开 **SFTP 文件面板**（支持终端 `cd` 路径联动、断点续传、一键 `sudo` 提权、双击在线编辑远端文本）与 **单机实时监控卡片**（CPU、内存、网络吞吐、磁盘分区一目了然）。

![SSH 终端 + SFTP + 单机实时监控](./assets/03-terminal-sftp-monitor.png)

---

### 3. 多主机实时监控大盘（免装远端 Agent）
打开顶部 **「监控大盘」** 标签，一屏同时盯住多台服务器的 CPU、内存、网络流量实时流式曲线，异常主机一键跳回终端排查。

![多主机实时监控大盘](./assets/09-monitor-dashboard.png)

---

### 4. 高危命令安全护盾：关键时刻拉住手滑
内置 **43 条离线高危规则**（覆盖 Linux / macOS / Windows / 华为 / H3C / Cisco，支持多行粘贴扫描）。误敲 `rm -f /etc` 等危险命令时，底部先标红预警，按下回车立即弹窗拦截，必须手动键入 `CONFIRM` 才放行，还可一键调用 **AI 深度风险分析**。

![高危命令实时拦截确认弹窗](./assets/04-risk-guard.png)

---

### 5. 终端内置 AI 命令助手：说人话直接出命令
按快捷键呼出 AI 助手，直接用中文描述需求（如「递归创建目录 test1 至 test10」），自动结合当前系统环境（Ubuntu / Debian / CentOS / PowerShell）生成多条候选命令，**自动脱敏上下文**，按 `Tab` 一键填入命令行，不自动盲执行。

![终端内置 AI 命令助手](./assets/05-ai-assistant.png)

---

### 6. 原生 RDP / VNC 远程桌面：告别来回切窗口
Windows 远程桌面（RDP）与 Linux 桌面（VNC）直接在标签页内丝滑打开，和 SSH 会话同屏切换，无需额外打开 `mstsc`。

![原生 RDP 远程桌面](./assets/06-rdp-desktop.png)

---

### 7. Agent 工具（MCP）：让 AI 帮你安全运维
一键生成 MCP 接入提示词，复制粘贴到 **Antigravity / Cursor / Claude / Codex / Workbuddy** 等外部 AI Agent，即可按你指定的权限范围（全部开放 / 安全只读 / 自定义主机）安全操控服务器，**本地 stdio 模式，主机密码绝不进入大模型上下文**，高危操作依然弹窗由你审批。

![Agent 工具 MCP 一键接入](./assets/07-mcp-agent.png)

---

### 8. 堡垒机同步、连接审计与高危防护策略
支持 JumpServer 令牌直连（koko 录像审计）、本机 JSONL / Syslog / Webhook 连接审计、多客户端一键导入（MobaXterm / Xshell / FinalShell / SecureCRT / PuTTY / OpenSSH），老工具迁移零成本。

![设置页：堡垒机同步、连接审计与安全防护](./assets/08-settings-jumpserver.png)

---

## 快速下载与安装

1. 前往 **[Releases 页面](https://github.com/kalen2482/ChatXterm-Releases/releases/latest)** 下载最新的 `ChatXterm-x.x.x-win64.msi` 安装包；
2. 双击安装即可使用（内置应用内「检查更新」，后续新版本一键升级）；
3. 如需从老工具迁移，按 `Ctrl+Shift+P` 打开命令面板，搜索 **「多客户端会话导入」** 即可一键导入已有会话。

> 💬 使用过程中遇到问题或有功能建议，欢迎直接在本仓库提交 [Issue](https://github.com/kalen2482/ChatXterm-Releases/issues)！
