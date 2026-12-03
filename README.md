<div align="center">

# T3 Code · Huanvel 发行版

**基于开源项目 [T3 Code](https://github.com/pingdotgg/t3code) 深度定制的多引擎 AI 编程工作台**  
开箱直连 **[Huanvel 中转站](https://huanvel.com)** · 一站式驱动 **Claude Code / Codex / Gemini (反重力) / Grok** · 桌面端 + Android 手机端协同

[![Latest Desktop](https://img.shields.io/badge/Windows%20桌面端-v0.1.30-2563eb?style=for-the-badge&logo=windows)](https://github.com/pumpkinn-sn/huanvel-studio-releases/releases/tag/v0.1.30)
[![Latest Android](https://img.shields.io/badge/Android%20手机端-v2.4.2-16a34a?style=for-the-badge&logo=android)](https://github.com/pumpkinn-sn/huanvel-studio-releases/releases/tag/mobile-v2.4.2)
[![Huanvel](https://img.shields.io/badge/Huanvel%20中转站-huanvel.com-7c3aed?style=for-the-badge)](https://huanvel.com)

</div>

---

## 立即下载

> 覆盖安装会完整保留本地项目、会话历史与配置，无需卸载旧版。

| 平台 | 最新版本 | 推荐下载（自动分流 CDN） | GitHub 直链 | 更新方式 |
| :--- | :---: | :--- | :--- | :--- |
| **Windows (x64)** | `v0.1.30` | [下载安装器 (.exe)](https://huanvel.com/releases/desktop/T3-Code-0.1.30-x64.exe) | [GitHub Release](https://github.com/pumpkinn-sn/huanvel-studio-releases/releases/tag/v0.1.30) | 客户端内置差分增量自动更新 |
| **Android (arm64-v8a)** | `v2.4.2` | [下载安装包 (.apk)](https://huanvel.com/releases/mobile/T3-Code-2.4.2-android-arm64.apk) | [GitHub Release](https://github.com/pumpkinn-sn/huanvel-studio-releases/releases/tag/mobile-v2.4.2) | 启动自动提醒 /「设置 → 关于 → 检查更新」 |

- Android `v2.4.2` SHA-256：`95a701bd0726008d02dd553cb0e8dfa69eb27bb759df47ae27edd5ed43501364`

---

## 基于 T3 Code，我们重点优化了什么？

本项目 Fork 自 [pingdotgg/t3code](https://github.com/pingdotgg/t3code)，在持续同步上游新特性的同时，针对国内网络环境、多模型中转站与日常高频开发场景做了大量工程优化：

### 1. 原生直连 Huanvel 中转站，一键登录免手配 Key
- **默认浏览器安全授权**：点击登录直接拉起系统默认浏览器（Windows 桌面端 & Android 独立浏览器 App），直接复用浏览器已保存的账号密码与登录态；支持 PKCE 授权与后台恢复，避免内置小窗反复输密码。
- **自动多通道路由**：登录后自动为 **Claude、OpenAI (Codex)、Gemini (反重力)、Grok** 分配并维护调用凭证，可按通道自由选择 **套餐分组** 或 **余额分组**，退出登录自动吊销通道凭证。
- **实时用量与额度面板**：客户端内直接查看账户余额及各套餐 **5 小时 / 7 天配额窗口**，用多少一目了然。
- **内置本地安全代理**：通过本地回环代理（Loopback Proxy）统一管理连接与鉴权，无需手动改环境变量或到处粘贴 API Key；同时也兼容使用你自己的官方 CLI / 自定义 Key。

### 2. 内置锁定版 Agent 引擎，开箱即用
- Windows 安装包直接内置经过兼容性验证的 **Claude Code、Codex、Gemini CLI** 引擎，不依赖本机全局 Node / npm 环境，彻底避免上游 CLI 突发升级导致的协议破坏或启动失败。

### 3. 跨工具会话历史同步 & 增量导入
- **一站汇总多端历史**：支持一键扫描并导入本机 **Claude Code、Codex、反重力（Antigravity）** 的历史对话记录。
- **智能项目归属与去重**：自动将嵌套工作区归类到真实 Git 仓库，将无工作区的反重力对话归档至专属「反重力」项目；外部工具继续聊产生的新消息可增量同步，不会刷屏生成重复会话。
- **导入会话可直接分叉（Fork）**：导入的历史会话不仅可读，还能直接基于上下文继续对话或 Fork 新分支探索方案。
- **超大历史秒级解析**：针对上百 MB 的长会话和 zstd 压缩记录采用头尾窗口流式读取，大幅降低内存占用，防止扫描导入卡死。

### 4. Tab 意图预测与行内补全（Ghost Text）
- 在输入框打字时实时给出上下文相关的灰色行内提示，按 `Tab` 一键补全，覆盖 **Claude、Codex、Gemini** 全模型通道。
- 针对 **中文输入法（IME 组合输入）** 与快速切换线程做了专项防误触处理，写中文提示词一样丝滑。

### 5. 手机端远程掌控（局域网优先 + 自托管中继）
- 桌面端与 Android 手机端登录同一个 Huanvel 账号即可无缝配对，手机上实时查看任务进度、审批终端/文件改动、随时下发新需求。
- **LAN-first 局域网优先**：手机和电脑在同一局域网时自动直连低延迟；外出切移动网络时自动通过自建 `relay.huanvel.com` 加密中继保持连接。

### 6. Gemini CLI / MCP / Subagent 深度增强
- **Gemini 体验打磨**：支持推理强度分组（默认 `medium`）、自动迁移反重力导入会话、修复取消任务导致的历史丢失与思考块格式异常。
- **MCP 增强**：支持 HTTP MCP 与延迟加载代理（Deferred MCP Proxy），避免工具过多触发上限。
- **多 Agent 可视化**：活跃子 Agent（Subagent）自动展开展示执行状态，复杂任务进度清晰可控。

### 7. Windows & Android 稳定性与更新体验优化
- **Windows 专项修复**：修复特定 Windows 环境下 `dbghelp.dll` 导致的启动死锁/卡封面问题；支持最小化到系统托盘；基于 `.blockmap` 的高速差分增量更新。
- **Android 专项修复**：修复启动卡图标问题；内置轻量在线更新检测；通过 GitHub Releases CDN 分发安装包。
- **脱敏报错遥测**：客户端异常自动脱敏上报（自动过滤 Token / API Key / 用户名路径，绝不上传代码与对话内容），帮助团队第一时间定位和修复问题。

---

## 3 步快速上手

1. **安装桌面端**：下载上方 Windows `.exe` 安装包并运行（已内含核心引擎，无需额外配置环境）。
2. **登录 Huanvel 账号**：打开应用 → 进入「设置 → 账号」点击 **登录** → 在默认浏览器完成 [huanvel.com](https://huanvel.com) 授权 → 按需选择各通道对应的套餐或余额分组即可开始对话。
3. **（可选）导入历史 & 配对手机**：
   - 在「设置 → 账号 → 导入会话」中勾选项目，一键同步本机 Claude Code / Codex / 反重力历史。
   - 手机安装上方 Android `.apk` 并登录同一 Huanvel 账号，即可远程连接你的电脑工作台。

---

## 常见问题

<details>
<summary><b>Windows 首次安装提示 SmartScreen「已保护你的电脑」？</b></summary>

当前安装包未购买商业代码签名证书，Windows Defender SmartScreen 可能会弹出提示。点击 **「更多信息」→「仍要运行」** 即可正常安装。安装器均直接从本仓库 GitHub Releases 分发，可核对 Release 里的 `latest.yml` 校验值。

</details>

<details>
<summary><b>升级新版本会丢失本地会话记录或配置吗？</b></summary>

不会。桌面端自动更新或手动覆盖安装、Android 端覆盖安装（同一 `CN=Huanvel Studio` 签名）均完整保留本地数据库、登录态与偏好设置。

</details>

<details>
<summary><b>我一定要用 Huanvel 中转站吗？可以用自己的 Key 或官方订阅吗？</b></summary>

不强制。你可以直接登录 Huanvel 中转站享受免配置多模型套餐/余额计费，也可以在设置中按需接入自己的 API Key 或本机 Provider 配置。

</details>

---

## 致谢

- 上游开源项目：**[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** — 本发行版基于 T3 Code 构建，衷心感谢上游团队的卓越工作。
- 本仓库用于发布 **T3 Code · Huanvel 发行版** 的二进制安装包与自动更新清单；如有使用问题或建议，欢迎在 [Issues](https://github.com/pumpkinn-sn/huanvel-studio-releases/issues) 反馈，或访问 **[huanvel.com](https://huanvel.com)**。
