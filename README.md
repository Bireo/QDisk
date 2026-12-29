<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg" />
  <img src="docs/assets/banner-light.svg" alt="轻盘 QDisk — Windows 本地文件整理、磁盘清理与压缩包管理工具" width="100%" />
</picture>

<p>
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

<p>
  <a href="https://bireo.github.io/QDisk/"><img src="https://img.shields.io/badge/Live%20Site-bireo.github.io%2FQDisk-D97706?style=flat-square" alt="Live Site" /></a>
  <a href="https://github.com/Bireo/QDisk/releases/latest"><img src="https://img.shields.io/github/v/release/Bireo/QDisk?style=flat-square&color=2ea043&label=Release" alt="Latest Release" /></a>
  <a href="https://github.com/Bireo/QDisk/releases"><img src="https://img.shields.io/github/downloads/Bireo/QDisk/total?style=flat-square&color=0f766e&label=Downloads" alt="Total Downloads" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square" alt="MIT License" /></a>
  <a href="#下载与安装"><img src="https://img.shields.io/badge/Windows-10%2F11%20x64-1e293b?style=flat-square" alt="Windows 10/11 x64" /></a>
</p>

<p>
  <a href="#实机演示">实机演示</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#为什么是轻盘">为什么是轻盘</a> ·
  <a href="#核心功能">核心功能</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#性能实测与本地构建">性能实测与本地构建</a>
</p>

<a href="https://bireo.github.io/QDisk/">
  <img src="docs/assets/social-preview.png" alt="轻盘 QDisk 界面预览" width="100%" />
</a>

</div>

---

## 实机演示

https://github.com/user-attachments/assets/5f6b97b1-588c-4c9b-a246-e84c9946924a

<p align="center"><sub>1080p Windows 实机录屏（含浅色 / 深色主题），也可在 <a href="https://bireo.github.io/QDisk/#film">官网按章节查看</a> 或下载 <a href="https://github.com/Bireo/QDisk/releases/download/v1.46.2/qdisk-promo.mp4">MP4 原片 (8.5 MB)</a></sub></p>

---

## 下载与安装

仅支持 **Windows 10 / 11 (x64)**，默认无需管理员权限运行，仅在访问受限目录时按需请求 UAC 提权。

| 发行包 | 文件名模式 | 体积 | 说明 |
|---|---|---|---|
| 安装版 | `QDisk_*_x64-setup.exe` | 约 `20.7 MB` | NSIS 当前用户安装，从 [GitHub Releases](https://github.com/Bireo/QDisk/releases/latest) 获取 |
| 便携版 | `QDisk_*_x64-portable.zip` | 约 `25.1 MB` | 解压后运行 `tidy-assistant.exe`，更新替换失败自动回滚 |
| 校验清单 | `SHA256SUMS.txt` | — | 每次发布附带完整哈希，内置更新器安装前强制核验 SHA-256 |

- **数据隔离**：配置、自定义 YAML 规则与撤销日志统一存放在 `%LOCALAPPDATA%\整理助手数据`，重装或升级不会覆盖个人数据。
- **官网入口**：[bireo.github.io/QDisk](https://bireo.github.io/QDisk/)；遇到误判或希望补充目录白名单，欢迎在 [Discussions](https://github.com/Bireo/QDisk/discussions) 或 [Issues](https://github.com/Bireo/QDisk/issues) 反馈。

---

## 为什么是轻盘

常见 Windows 清理工具和压缩软件往往存在两个问题：改盘前不给清单、删完无法撤销，或者塞满弹窗广告与后台遥测。轻盘只做本地文件管理该做的事：

| 对比维度 | 轻盘 QDisk | 传统清理 / 压缩工具 |
|---|---|---|
| 文件整理安全性 | 强制先预演（展示目标路径与跳过原因），1,000 文件移动后约 `1.39 s` 全量撤销 | 一键盲扫直接改盘或删除，缺少事务日志与可还原路径 |
| 压缩包处理 | 7 种格式（ZIP / 7Z / RAR / TAR / TAR.GZ / BZ2 / XZ），Rust 4 档并发最高 `304.3 MB/s`，无广告，内置路径穿越与炸弹拦截 | 弹窗广告、捆绑推广或付费墙，高并发下难以随时暂停 / 取消 |
| AI 磁盘排查 | 调用本地扫描工具，入参与耗时全程透明；涉及删除生成勾选确认卡片；停止生成 `0.31 ms` 断开底层 WinHTTP | 上传目录元数据到云端，或黑盒自动执行清理命令 |
| 权限与保护边界 | 默认跳过 `.git`、`.ssh`、系统目录与未完成下载，日常无管理员权限运行 | 常驻后台服务，默认提权扫描并容易误伤工程目录 |

---

## 核心功能

完整界面大图与交互说明见 [官网](https://bireo.github.io/QDisk/)，以下是四个高频场景的实机截图。

### 1. 文件整理：先预演，可撤销

扫描下载目录或任意目标文件夹时，先列出每个文件的目标分类和跳过原因，确认前不改动磁盘。底层默认跳过代码仓库、系统目录以及浏览器未下载完的临时文件。

实测 1,000 个混合文件归类耗时约 `1.79 s`，撤销还原至原路径约 `1.39 s`。除内置分类外，支持编写自定义 YAML 规则。

![文件整理预演界面](docs/assets/screenshots/02-organize.png)

### 2. 本地 AI 磁盘排查

内置 AI 助手仅通过本地扫描工具获取真实目录占用，每次工具调用的参数、结果和耗时均可展开核查。任何删除或清理建议都会渲染为勾选确认卡片，必须人工确认后才执行。

对话中点击文件路径默认在软件内高亮定位（旁附打开系统资源管理器按钮），避免误点直接运行 `.exe`；访问 `WindowsApps` 等受限目录支持按需提权；点击停止生成直接关闭底层 WinHTTP 句柄（实测中位数 `0.31 ms` 中断）。

![本地 AI 助手界面](docs/assets/screenshots/01-ai-assistant.png)

### 3. 多格式压缩包管理

支持 **ZIP / 7Z / RAR / TAR / TAR.GZ / BZ2 / XZ** 的目录预览、解压与创建，无弹窗广告。

提供 4 档 CPU / I/O 并发限速，处理大包时支持块级暂停与取消；同名冲突可选覆盖或保留两者（自动改名），被覆盖文件保留单次撤销恢复；解压链路内置 Zip-Slip 路径穿越与异常膨胀拦截。

![压缩包管理界面](docs/assets/screenshots/03-archive.png)

### 4. 分级缓存清理、大文件排查与跨盘迁移

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/screenshots/04-cache.png" alt="分级缓存清理" width="100%" /><br />
      <sub>分级缓存清理（默认仅勾选可重建项）</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/screenshots/05-space-tools.png" alt="大文件排行与数字签名" width="100%" /><br />
      <sub>大文件排行与可执行文件 Authenticode 签名校验</sub>
    </td>
  </tr>
</table>

- **分级缓存清理**：默认仅勾选浏览器缓存、系统临时目录与构建缓存等可重建内容；聊天记录、个人文档、系统目录与 `.git` / `.ssh` 默认受保护。
- **大文件与签名核验**：按体积排行定位大文件，读取可执行文件的 Authenticode 数字签名以确认发布厂商。
- **跨盘迁移**：迁移前预检目标盘剩余空间，严格按「复制 -> 哈希校验 -> 写事务日志 -> 原子替换」执行。

---

## 系统架构

轻盘采用「轻量原生前端 + Rust 系统层 + 常驻 Python 文件引擎」分层设计，不引入 Electron 或前端构建框架（前端原生 ES Modules 约 `2.0 MB`，无 `node_modules`）：

```mermaid
flowchart LR
    UI["原生 ES Modules 前端 (12 页 / 无构建打包)"]

    subgraph Rust["Tauri v2 + Rust 核心外壳"]
        ARC["archive/ (4 档并发 ZIP·7Z·RAR·TAR)"]
        HTTP["WinHTTP 代理 (0.31 ms 中断 / UAC 定位)"]
        WALK["indexwalk (高速目录遍历)"]
        UPD["updater.rs (SHA-256 校验与回滚)"]
    end

    subgraph Py["Python 3.11 + SQLite FTS5 常驻引擎"]
        PLAN["Dry-Run 预演与撤销日志"]
        CLEAN["分级缓存清理与跨盘迁移"]
        FTS["SQLite FTS5 全文检索索引"]
    end

    DATA["%LOCALAPPDATA%\\整理助手数据 (配置 / 规则 / 撤销栈)"]
    DISK["本地 NTFS 磁盘 (默认保护 .git / .ssh / 系统目录)"]

    UI <--> Rust
    Rust <--> Py
    WALK --> FTS
    ARC --> DISK
    PLAN --> DATA
    PLAN --> DISK
    CLEAN --> DISK
```

---

## 性能实测与本地构建

<details>
<summary>实测性能数据（本机实测，无估算）</summary>

测试环境：AMD Ryzen 9 5900HX (8C/16T) · Windows 11 x64 · NVMe SSD。

| 测试项 | 样本条件 | 实测结果 | 备注 |
|---|---|---|---|
| AI 阻塞中断 (`ai_cancel`) | 本地 `TcpListener` 挂起 `WinHttpReceiveResponse`（5 次） | 中位数 `0.31 ms`（239–323 µs） | 跨线程关闭 WinHTTP 句柄 |
| 1,000 文件整理与撤销 | 1,000 个混合文件（10 扩展名，5 分类） | 扫描 `306.5 ms` · 移动 `1.79 s` · 撤销 `1.39 s` | `1000/1000` 完整移动与还原 |
| 10,001 文件索引与检索 | 50 子目录 × 200 文件 + 目标 PDF（30 次 FTS5 查询） | 建库 `68.4 ms` · 检索中位数 `6.53 ms` | Rust `indexwalk` + SQLite FTS5，P95 `7.23 ms` |
| 引擎冷启与 RPC 往返 | `tidy.py --engine` 冷启 + 20 次热态 `ping` | 冷启 `224.4 ms` · 往返 `0.10 ms` | 常驻进程通信 |
| 产物大小 | Release 正式包 | 主程序 `5.56 MB` · 安装包 `20.7 MB` · 便携包 `25.1 MB` | 原生 JS 前端约 `2.0 MB`（无 `node_modules`） |
| 自动化测试 | `build.ps1` 构建前执行 | 370+ 项通过，Release 0 警告 | Python 237 + Rust 62 + 前端/官网自测 |

#### Rust 压缩模块四档并发测试（64 MB 混合集：75% JSON + 25% PNG，32 文件）

| 档位 | 线程数 (16T) | CPU / I/O 占空比 | 压缩耗时与速率 | 相对节约档 | 解压吞吐（含页缓存） |
|---|---|---|---|---|---|
| 节约 (`saver`) | `1` | `35% / 25%` | `3,025.6 ms` · `21.2 MB/s` | `1.0×` | `852.6 MB/s` |
| 平衡 (`balanced`) | `6` | `65% / 50%` | `696.3 ms` · `91.9 MB/s` | `4.3×` | `2,998.6 MB/s` |
| 高性能 (`performance`) | `10` | `85% / 75%` | `210.3 ms` · `304.3 MB/s` | `14.4×` | `3,844.1 MB/s` |
| 超线程 (`hyper`) | `16` | `100% / 100%` | `235.1 ms` · `272.3 MB/s` \* | `12.8×` | `2,661.5 MB/s` |

> \* 64 MB 属于短任务，16 线程建池开销略高于 10 线程；处理 GB 级压缩包时 `hyper` 档更明显。

</details>

<details>
<summary>技术栈、本地编译与扩展接口</summary>

#### 技术构成

- **主壳与核心模块**：Tauri v2 + Rust（`archive/` 并发压缩、`updater.rs` 在线更新、`main.rs` WinHTTP 网关与文件定位、`indexwalk` 目录遍历）
- **文件引擎**：Python 3.11 + SQLite FTS5
- **界面**：原生 HTML / CSS / ES Modules，无前端构建打包依赖
- **第三方组件**：`tauri-plugin-single-instance`、`windows-sys`、`zip`、`sevenz-rust2`、`lzma-rust2`、`flate2`/`zlib-rs`、`bzip2`、`tar`、`sha2`、`walkdir`、`rfd`、`libloading`，以及按需下载并校验 SHA-256 的官方 `UnRAR64.dll`（详见 [THIRD_PARTY.md](THIRD_PARTY.md)）

#### 本地开发与构建

环境要求：Windows x64（**源码路径必须为纯 ASCII**）、Rust 1.80+、Python 3.11+、Node.js 20+、PowerShell 7 (`pwsh`)、NSIS 3.x。

```powershell
git clone https://github.com/Bireo/QDisk.git
cd QDisk

# 前端与官网自测
node src/web/js/ai/md.selftest.mjs
node src/web/js/ai/pages.selftest.mjs
node src/web/js/ai/website.selftest.mjs

# Python 与 Rust 单元测试
python -m unittest discover -s src/engine -p "test_*.py" -v
cargo test --release --manifest-path src/src-tauri/Cargo.toml

# 完整测试 + 打包安装版、便携版和 latest.json
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Bump patch
```

#### 扩展点

| 扩展层 | 文件位置 | 注册方法 |
|---|---|---|
| 前端页面与钩子 | `src/web/js/app.js` | `App.registerPage({ id, zh, en, icon }, { mount, unmount })` / `App.on(event, fn)` |
| AI 工具动作 | `src/web/js/ai/registry.js` | `AIRegistry.register(name, { label, risk, schema, run })` |
| Python 引擎 RPC | `src/engine/tidy.py` | `tidy.register_engine_method("custom.op", handler, meta={...})` |
| Rust 压缩格式 | `src/src-tauri/src/archive/registry.rs` | 实现 `ArchiveCodec` trait 并注册 |

私有化/自建更新源说明见 [发包与在线更新指南](docs/01-当前版/发包与在线更新指南.md)。参与开发请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [SECURITY.md](SECURITY.md)。

</details>

<details>
<summary>赞赏支持（可选）</summary>

轻盘免费开源且无广告。如果它平时帮你省下了时间，欢迎点个 Star 或随心请作者喝杯咖啡：

<div align="center">
  <table>
    <tr>
      <td align="center" width="240">
        <img src="website/assets/sponsor/wechat.jpg" width="180" alt="微信赞赏码" /><br />
        <sub>微信支付</sub>
      </td>
      <td align="center" width="240">
        <img src="website/assets/sponsor/alipay.jpg" width="180" alt="支付宝赞赏码" /><br />
        <sub>支付宝</sub>
      </td>
    </tr>
  </table>
</div>

</details>

---

<div align="center">

<a href="https://star-history.com/#Bireo/QDisk&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Bireo/QDisk&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Bireo/QDisk&type=Date" />
    <img alt="QDisk Star History" src="https://api.star-history.com/svg?repos=Bireo/QDisk&type=Date" width="640" />
  </picture>
</a>

<p>
  基于 <a href="LICENSE">MIT License</a> 开源 · <a href="CONTRIBUTING.md">贡献指南</a> · <a href="SECURITY.md">安全策略</a> · <a href="CODE_OF_CONDUCT.md">行为准则</a>
</p>

More from Bireo: [Biro](https://github.com/Bireo/Biro) · [Qlink](https://github.com/Bireo/Qlink) · [QDisk](https://github.com/Bireo/QDisk) · [ShipForge](https://github.com/Bireo/ShipForge) · [solidworks-modeling-skill](https://github.com/Bireo/solidworks-modeling-skill)

</div>
