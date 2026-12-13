# Antigravity 桌面端简体中文汉化与用量监控增强包

> **适用软件**：Google Antigravity 桌面客户端（Windows / macOS / Linux 全平台）  
> **上游项目**：基于开源项目 [Silas-02/antigravity-desktop-cn](https://github.com/Silas-02/antigravity-desktop-cn)（MIT License）整理分享与功能增强

本项目提供 **Google Antigravity 桌面客户端** 的一键简体中文汉化、上下文占用监控、每秒 Token 生成速率（`t/s`）以及 **5 小时滚动配额 / 总（每周）配额剩余显示**，支持自动备份原文件与随时一键无损还原官方英文。

---

## ✨ 核心功能

1. **全界面简体中文汉化（安全内容隔离）**
   - 覆盖顶部系统菜单、侧边栏、设置面板、右键菜单、托盘菜单、更新弹窗、引导页、插件市场与 MCP 服务器商店。
   - **绝不篡改用户数据**：内置内容隔离机制，自动跳过对话正文、模型思考流、文件树路径、代码块与终端输出，仅翻译固定 UI 文案。

2. **上下文窗口与缓存命中监控**
   - 在对话输入框左下角显示当前会话的上下文占用比例圆环（`<70%` 正常 / `70%~90%` 偏高 / `≥90%` 接近上限）。
   - 鼠标悬停预览、点击固定详情浮卡，查看已用 Token、剩余可用、窗口上限、本次/累计缓存命中率，以及点击 **“构成”** 查看各分类占比。

3. **每秒 Token 生成速率（`t/s`）**
   - 在模型选择器旁常驻显示最近一轮响应的输出速率（`XX t/s`），悬停可查看输出 Token 数、耗时与会话平均速率。

4. **5 小时 & 总（每周）剩余配额显示（增强功能）**
   - 在工具栏紧邻 `t/s` 胶囊显示账号配额胶囊（`5h XX% · 总 XX%`），配备绿/黄/红三色预警状态点。
   - 悬停可查看各模型剩余配额与重置倒计时，浮卡底部同步展示 **5 小时剩余** 与 **总配额剩余**。

5. **自动备份与一键无损还原**
   - 首次注入前自动在客户端 `resources` 目录创建原始 `app.asar.bak` 备份文件。
   - 如需恢复官方英文原版，运行还原脚本即可秒级无损还原。

---

## 📦 目录与脚本说明

本仓库同时包含 Windows、macOS、Linux 三端入口脚本，底层共用同一套 `localization_engine.js`、`context_monitor.js` 与 `dicts/` 词典：

| 平台 | 一键安装汉化 | 一键还原官方英文 | 说明 |
| :--- | :--- | :--- | :--- |
| **Windows** | `Windows-安装简体中文.bat` | `Windows-还原官方英文.bat` | Windows 批处理脚本，直接双击运行 |
| **macOS** | `macOS-安装简体中文.command` | `macOS-还原官方英文.command` | macOS 终端脚本，右键 → 打开执行 |
| **Linux / macOS 终端** | `./install.sh` | `./uninstall.sh` | 终端 Shell 脚本（Windows 无需使用） |

> 💡 **为什么 Windows 目录下也有 `.command` 和 `.sh` 文件？**  
> 本项目为跨平台统一仓库，不同后缀只是对应不同操作系统的启动入口。分享给朋友时，**请打包或克隆整个项目文件夹**（不要只单独发送 `.bat` 或 `.command` 文件）。

---

## 🚀 使用方法

### 前置要求

安装前请确保电脑已安装 **Node.js**（推荐 LTS 长期支持版本，Pure Node.js 原生标准库实现，运行无需额外 `npm install`）：

- **Windows**：前往 [nodejs.org](https://nodejs.org/) 下载安装，或执行 `winget install OpenJS.NodeJS.LTS`
- **macOS**：`brew install node`
- **Ubuntu / Debian**：`sudo apt update && sudo apt install -y nodejs`

### 1. 获取项目

```bash
git clone <你的仓库地址>
cd antigravity-desktop-cn-plus
```
*(或直接点击 GitHub 页面右上角 `Code` → `Download ZIP` 下载并解压到本地文件夹)*

### 2. 安装汉化（以 Windows 为例）

1. 直接双击运行 **`Windows-安装简体中文.bat`**（仅当权限不足时右键选择“以管理员身份运行”）。
2. 按提示选择左上角品牌显示方式（按 `Enter` 默认保留英文 `Antigravity`，或输入 `2` 隐藏）。
3. 脚本会自动关闭运行中的 Antigravity、备份 `app.asar` 为 `app.asar.bak`、注入汉化与监控模块，并在完成后自动重启客户端。

#### macOS / Linux 用户
- **macOS**：在访达中右键点击 `macOS-安装简体中文.command` → 选择 **“打开”**；或在终端进入目录运行 `./install.sh`。
- **Linux**：在终端进入目录运行 `./install.sh`（若安装在系统目录且提示权限不足，可使用 `sudo ./install.sh`）。

### 3. 一键还原官方英文

- **Windows**：双击运行 **`Windows-还原官方英文.bat`**。
- **macOS**：右键打开 **`macOS-还原官方英文.command`** 或运行 `./uninstall.sh`。
- **Linux**：运行 `./uninstall.sh`（系统目录加 `sudo`）。

---

## ⚠️ 常见问题

- **官方客户端更新后又变回英文了怎么办？**  
  Google Antigravity 自动更新时会用新版 `app.asar` 覆盖已打补丁的文件，这是正常现象。更新完成后重新双击运行一次 **`Windows-安装简体中文.bat`**（或对应系统脚本）即可恢复中文与配额/速率监控。
- **会修改我的对话记录或本地代码吗？**  
  不会。补丁仅作用于客户端桌面壳与 UI 渲染层，不会改动任何工作区文件、代码或聊天历史。
- **提示“未检测到 Node.js 环境”**  
  请先安装 Node.js LTS 版本后重新打开脚本。

---

## 📸 效果预览

![欢迎页与登录新手引导](./showimg/showlogin.png)

![主编辑器界面与菜单](./showimg/showmain.png)

![详细参数设置面板](./showimg/showmenu.png)

![上下文窗口占用与速率监控浮卡](./showimg/showcontext.png)

---

## 🙏 致谢与开源协议

- **原作者致谢**：本项目核心汉化引擎、词典与上下文/速率监控架构均来自开源项目 **[Silas-02/antigravity-desktop-cn](https://github.com/Silas-02/antigravity-desktop-cn)**（MIT License），衷心感谢原作者 **Silas-02** 的开源贡献与工程化重构！
- **上游项目致谢**：同时感谢更上游的开拓者 **[qqxpee/antigravity2-cn](https://github.com/qqxpee/antigravity2-cn)**（MIT License）以及 **[yiheng8023/antigravity-chinese](https://github.com/yiheng8023/antigravity-chinese)**（MIT License）及其所有贡献者。
- **增强说明**：本仓库在原版基础上补充了面向多端用户的脚本使用说明文档，并在 `context_monitor.js` 中扩展了 5 小时滚动配额与总/每周配额剩余显示。

本项目遵循 [MIT License](./LICENSE) 开源。
