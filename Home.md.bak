# DSH Desktop 完整文档

DeepSeek Harness（`dsh`）的 macOS 社区桌面外壳 —— 全部文档集中于本页。

> **定位声明**：社区项目，非 DeepSeek 官方出品，与官方无隶属、合作或背书关系。本软件按"现状"提供，使用产生的风险由使用者自担。简版免责声明见文末，完整版见[主仓库 README](https://github.com/Farverge/DSH-MacOS#免责声明)。

## 目录

- [一键安装](#一键安装)
- [使用指南](#使用指南)
- [架构](#架构)
- [构建与发版](#构建与发版)
- [更新机制](#更新机制)
- [安全与风险](#安全与风险)
- [体检命令 Doctor](#体检命令-doctor)
- [常见问题 FAQ](#常见问题-faq)
- [版本历史 Changelog](#版本历史-changelog)

## 一键安装

打开终端，复制粘贴这一条命令：

```bash
curl -fsSL https://raw.githubusercontent.com/Farverge/DSH-MacOS/main/install.sh | bash
```

也可以**复制这段命令发给 AI agent**，由它自动完成安装部署并处理所有提示。

脚本按三段式推进：

### ① 环境预检

| 检查项 | 判定 | 失败行为 |
|---|---|---|
| macOS 版本 ≥ 13 | FAIL 阻断 | 提示升级系统 |
| CPU 架构 | 信息展示 | — |
| Node.js 是否存在 | WARN 不阻断 | 给出 `brew install node` 指引 |
| curl / unzip / ditto 工具链 | FAIL 阻断 | 提示缺失项 |
| 既有安装版本检测 | 信息展示 | 升级场景自动识别 |
| 端口 3080 占用状况 | WARN 提示 | 说明运行时将走 attach 接管 |

### ② 下载安装

- 从 Releases 最新版拉取固定资产 `DSH.MacOS.Desktop.zip`
- 校验包内根级存在 `DSH Desktop.app`
- 若检测到正在运行的实例：先温和退出（3 秒宽限），退出失败则提示"下次重启生效"
- 原子替换 `/Applications`（不可写时回退 `~/Applications`）

### ③ 状态回馈

- 自动启动应用；15 秒内逐秒探测后端就绪（HTTP 200）
- 输出人读结论 + KEY=VALUE 摘要行（供 agent 直接解析）

手动方式：到 [Releases](https://github.com/Farverge/DSH-MacOS/releases) 下载 `DSH.MacOS.Desktop.zip`，解压后把 `DSH Desktop.app` 拖入应用程序文件夹。

---

## 使用指南


完整使用指南：安装、界面、设置、通知、导出与插件。进阶问题见 [FAQ](FAQ.md)。

> **定位声明**：社区项目，非 DeepSeek 官方出品，与官方无隶属或背书关系。完整免责声明见仓库 [README](../../README.md#免责声明)。

---

## 1. 安装

一键命令（推荐）：

```bash
curl -fsSL https://raw.githubusercontent.com/Farverge/DSH-MacOS/main/install.sh | bash
```

手动方式：到 [Releases](https://github.com/Farverge/DSH-MacOS/releases) 下载 `DSH.MacOS.Desktop.zip`，解压后把 `DSH Desktop.app` 拖入 /Applications。

前提：**macOS 13+**、已安装 **Node.js**（终端 `node -v` 有输出）。应用启动时会自动拉起 dsh 后端。

## 2. 界面入口

### 主窗口

- 后端未就绪 → 状态面板（检测中 / 启动中 / 已停止），含「启动服务器」按钮
- 就绪 → 切换为官方 Web GUI
- **连接中断时不会丢失页面**：顶部出现非交互横幅提示自动重试，恢复后自动消失；期间会话位置保留
- 深浅色跟随系统；沉浸式标题栏（红绿灯锚定 + 透明拖拽带，双击拖拽带最大化）

### 顶部菜单「服务器」

| 菜单项 | 作用 | 说明 |
|---|---|---|
| 启动 / 停止服务器 | 手动控制后端 | 外部实例（attach）时「停止」自动禁用——进程不归应用管理 |
| 刷新页面 | 重载 Web GUI | 布局 overlay 也会随刷新重新注入 |
| 显示主窗口 | 调到前台 | |
| 在浏览器中打开 | 用系统浏览器打开 3080 | |
| 前往开放平台 | 打开 platform.deepseek.com | 管理 API Key |
| 发送测试通知 | 验证通知通道 | |

关闭窗口 ≠ 退出（Dock 常驻）；彻底退出用 **Cmd+Q**。

## 3. 设置（Cmd+,）

| 区块 | 内容 |
|---|---|
| 服务器 | 端口（只读 3080）、启动命令、开机自动拉起后端、退出是否保持服务器 |
| 桌面集成 | 开机自动启动（SMAppService，需在 /Applications 且签名有效） |
| 菜单栏插件 | 可选 DSH Launcher 的信息与启停开关（未安装则整栏不显示） |
| 状态 | 服务器状态、连接地址、桥接插件信息（pid / 版本 / 运行时长） |
| 关于 | 应用版本、DSH 版本、检查更新 ×2、更新日志终端 |

修改「启动命令」立即生效（解析缓存随配置失效）；端口固定 3080 不可改。

## 4. 通知

- 基于 UserNotifications；首次启动请求授权
- 授权后在 系统设置 → 通知 自由管理
- 会话导出完成会发通知并自动在 Finder 中定位文件
- 「发送测试通知」验证通道

## 5. 会话导出

在官方界面导出会话时自动接管：保存到 `~/Downloads/session-log-<会话ID>.zip` → 系统通知 → Finder 定位。

## 6. 插件

### DSH Launcher（菜单栏常驻，独立仓库可选装）
鲸鱼图标常驻菜单栏，左键唤起主应用。安装于 `~/Library/Application Support/DSH Launcher.app`（启动台不显示）；不装不影响任何功能。

### 桥接插件 dsh-desktop-bridge（已内置）
随 v1.0.0 内置部署于 dsh 配置目录，为设置页「状态」提供 pid / 版本 / 运行时长，并为生态预留 `/api/desktop/notify` 原生通知通道。无需用户做任何事。

## 7. 服务器操作速查

- 手动启停：菜单「服务器」
- 彻底重来：`lsof -iTCP:3080 -sTCP:LISTEN` 找 PID kill，再重开应用
- 升级后端：设置 → 关于 → 检查 DSH 更新（详见 [Update](Update.md)）

## 8. 退出与卸载

退出：Cmd+Q（默认带走自启的后端；「保持运行」开启时除外）。

卸载：
1. Cmd+Q
2. 删除 `/Applications/DSH Desktop.app`
3. （若装了）删除 `~/Library/Application Support/DSH Launcher.app`
4. `killall Dock` 刷新残留图标

后端数据在 `~/.dsh/`，彻底清理请一并处理。

See also：[FAQ](FAQ.md) · [Update](Update.md) · [Build](Build.md)

## 附：排障速查表

| 现象 | 处理 |
|---|---|
| 找不到 dsh | 装 Node.js；启动命令保持默认 |
| 一直"启动中…" | 数秒等待；`lsof -iTCP:3080` 查占用 |
| 白屏 / 加载失败 | 菜单"服务器"→刷新页面；断连会有横幅自动重试 |
| 折叠侧栏按钮位置不对 | 刷新页面加载最新 overlay |
| 升级后系统权限异常 | `tccutil reset Accessibility com.deepseek-ai.dsh-desktop` 后重新勾选（一次性） |

## 附：一键安装脚本的三段式流程

1. **环境预检**：macOS 版本、架构、Node.js、必备工具、既有安装版本、端口 3080 占用状况
2. **下载安装**：拉取最新 Release，温和退出运行中的旧实例后替换升级
3. **状态回馈**：自动启动应用，15 秒内探测后端就绪，输出 KEY=VALUE 摘要供 agent 解析

只读体检模式见 [[Doctor]]。

---

## 架构


## 项目定位

DSH Desktop 是 DeepSeek Harness（`dsh`）的 macOS 社区桌面外壳，是一个「薄壳」：**不重写官方界面**，用原生 macOS 技术把官方 Web GUI 装进原生窗口，并代管 dsh 服务器进程生命周期。

```text
双击 App → 冷启动(约 1 秒) → 后端自动拉起 → 窗口内呈现官方 Web GUI
```

---

> 安全相关内容（上游未认证 RCE 事件、本项目回环边界与加固清单）见 [[Security]]。

## 分层架构

```text
┌────────────────────────────────────────────────────────────┐
│ ① UI 层（SwiftUI / AppKit）                                │
│    主窗口（状态面板 ⇄ WebView，断连横幅覆盖层）              │
│    「服务器」命令菜单 · Settings（Cmd+,）                    │
│    AppDelegate：沉浸式标题栏 · 红绿灯锚定 · 拖拽带           │
├────────────────────────────────────────────────────────────┤
│ ② Web 层（WebKit）                                         │
│    WKWebView 内嵌官方 GUI · 首次加载保护 · SPA 不打断       │
│    导出拦截 / 弹窗接管 / 权限处理 / 断连横幅                 │
│    desktop-layout.js：纯 CSS 布局 overlay（v3）             │
├────────────────────────────────────────────────────────────┤
│ ③ 进程层（ServerManager）                                  │
│    身份探测 attach → 唯一性复查 → 六级解析链(来源绑定缓存)   │
│    → spawn(zsh exec) → 双频健康轮询 → terminate+SIGKILL     │
│    更新链：查询→确认→镜像拉取→校验→清缓存→停服→重启          │
├────────────────────────────────────────────────────────────┤
│ ④ 桥接层                                                   │
│    dsh-desktop-bridge 插件（status / notify 路由）          │
│    BridgeClient 轮询 · MenuBarPluginManager                │
└────────────────────────────────────────────────────────────┘
```

## 各层要点

### ① UI 层

- 主窗口 `WindowGroup` 以 `server.status` 驱动分支；**running ↔ 连接中断之间共享同一 WebView 实例**（单一布尔决定分支身份），断连以非交互横幅覆盖提示，恢复即消失
- 「服务器」菜单的启停按钮在 starting 或外部实例（attach、`serverProcess == nil`）时禁用，避免无效操作
- 沉浸式标题栏：红绿灯锚定 (23,23)、透明拖拽带（双击最大化、边缘贴边由 AppKit 接管）、内容顶到顶
- 窗口菜单原生项裁剪问题的根因修复：**状态发布纪律**——秒级变化的数据（桥接明细 uptime 等）一律不走 `@Published`，防止高频 objectWillChange 拖动整个 scene 连同命令菜单重建

### ② Web 层

- **首次加载保护**：仅首次进入时发起加载；SPA 路由变化不重载根页面；手动刷新走菜单
- **导出拦截**：捕获 `/api/session.export` 导航，原生下载至 `~/Downloads` 并通知 + Finder 定位
- **弹窗接管**：`target=_blank` 在当前视图打开；麦克风/摄像头权限直接授予
- **overlay v3（纯 CSS，零 JS）**：选择器只依赖三类稳定信号——
  1. 官方 AppFrame 字面量 data 属性：`data-sidebar-collapsed` / `data-details-collapsed` / `data-dragging`（React 条件渲染为空串，规则统一加 `:not([…="false"])` 防御未来显式布尔化）
  2. 槽位锚点：官方渲染器给每个槽位 occupant 包 `<div data-slot="…" style="display:contents">`，`[data-slot="sidebar"] > [class*="_root"]` 可零歧义命中侧栏根
  3. CSS Modules 语义后缀包含匹配（`_frame`/`_sidebarCol`/`_collapsed`/`_rail`/`_settingsArea`/`sessionRow`…）
- 折叠几何：86px 外壳列 + 根节点左右各 25px 对称内边距（36px 内容盒恰居中，官方控件贴内容盒左缘排列）+ padding 过渡插值（尊重 `prefers-reduced-motion`）；鲸鱼图形含 2px 视觉配重位移

### ③ 进程层（ServerManager）

- **六级解析链**（零 PATH 依赖）：缓存命中（校验首 token 存在且与配置来源一致）→ 绝对路径 → 常见 bin 目录探测 → 登录 shell 解析 → 绝对 node 直跑 npx 缓存入口 → 绝对 npx 兜底。修改启动命令即时失效缓存
- **身份探测 attach**：HTTP 200 之外校验根 HTML 前 64KB 含 `__DSH_BOOT__`（lossy 解码防截断误判）；探测返回后复查进程归属，避免自启实例被误标为外部
- **唯一性保证**：spawn 前再次身份复核，已有实例转 attach，绝不双后端
- **停止**：terminate → 3s 超时 SIGKILL（以 Process 实例身份比对，重启场景不误杀）；`stopAndWait` 供退出与更新收尾
- **更新链**：查询（npm view，不停服）→ 用户确认 → 镜像拉取（registry.npmmirror.com + PTY 进度）→ 校验（退出码 + 版本号合规）→ 清理旧/残缺 npx 缓存（保护集 = 自身解析目标 + `ps` 快照中任何进程引用的目录，边界感知前缀同名目录）→ 停服 → 冷启动；任一步失败不动旧版；更新中退出有 `isUpdating` 保护

### ④ 桥接层

- **dsh-desktop-bridge**（源码随仓库 `bridge/`，部署副本在 `~/.dsh/profiles/node_modules/`）：
  - `GET /api/desktop/status`：pid / 版本 / 运行时长。版本经 `createRequire` 解析 `@deepseek-ai/dsh/package.json`（profile 内 @deepseek-ai 树是指向运行副本的符号链接，天然同版本）。语义约束：绝不报告插件自身版本
  - `POST /api/desktop/notify`：osascript 原生通知，供生态插件预留
- **BridgeClient**：仅轮询 status；连接状态变化才发 objectWillChange（见①的状态发布纪律）
- **MenuBarPluginManager**：按 bundleID 扫描 `~/Library/Application Support` 的可选 DSH Launcher

## 冷启动链路（本机实测）

```text
双击 App（launchd，PATH 极简）
  ├─ 身份探测 attach（无实例 → 继续）
  ├─ 解析链：缓存命中 0s / 首次约 +0.4s
  ├─ spawn：zsh -c "exec <绝对node> <绝对bin.js> --port"
  ├─ 0.5s 加密轮询发现就绪
  └─ WKWebView 加载官方 GUI
────────────────────────────────────────
就绪总耗时：约 1 秒
```

## 关键设计决策

1. **不重写官方 UI**：内嵌 WebView 让所有 Cordis 插件自动获得桌面 UI
2. **零 PATH 依赖**：解析链按确定性降级 + 来源绑定缓存，可插拔（未来内嵌运行时只需插入最高优先级一级）
3. **后端唯一**：spawn 前身份复核，杜绝双后端与误 attach
4. **状态发布纪律**：`@Published` 只承载"需要 UI 响应的低频状态变化"，秒级数据走普通属性
5. **更新安全**：先查后问、失败不碰旧版、更新中退出不误杀、清理不伤使用中目录
6. **布局不碰官方源码**：overlay 只挂稳定 hook，纯 CSS 与官方动画同帧生效

## 与"原生重写"对比

| 维度 | 内嵌 Web UI（本项目） | 原生重写聊天界面 |
|---|---|---|
| 内存 | node 进程 + 系统 WebKit（共享进程池） | 省渲染进程但失去生态 |
| 插件生态 | **100% 保留**，新插件自动获得桌面 UI | 每个插件 UI 都要重写 |
| 维护成本 | 跟随官方自动更新 | 需持续同步官方变化 |

---

> 安全相关内容（上游未认证 RCE 事件、本项目回环边界与加固清单）见 [[Security]]。

免责声明见仓库 [README](../../README.md#免责声明)

---

## 构建与发版


本页说明如何从源码构建 DSH Desktop，以及分发注意事项。

> 环境要求：macOS 13+、Command Line Tools（含 swiftc），无需完整 Xcode。开发机实测 macOS 15.2 / arm64。

## 快速构建

```bash
bash scripts/build.sh
open "build/DSH Desktop.app"
```

## 构建脚本做了什么

`scripts/build.sh` 依次执行：

1. **工具链修复**：CLT 半更新状态导致 `redefinition of module 'SwiftBridging'` 时，生成 `-vfsoverlay` 自动绕过
2. **编译**：`swiftc -O` 编译 `Sources/DSHDesktop/*.swift` → `.build/DSHDesktop`
3. **组装 bundle**：Contents/MacOS + Contents/Resources，拷入二进制与 Info.plist（版本 1.0.0）
4. **图标**：`make-icon.swift` 以 `whale.svg` 矢量源生成 `AppIcon.icns`（白底黑鲸）+ 菜单栏模板 PNG
5. **资源**：拷贝 overlay（`Resources/overlays/*.js`）
6. **签名——稳定化 ad-hoc**：

```bash
codesign --force --deep -s - \
  --requirements '=designated => identifier "com.deepseek-ai.dsh-desktop"' \
  "$APP"
```

### 为什么是"稳定化 ad-hoc"

普通 ad-hoc 签名的 Designated Requirement 锁定为 cdhash，**每次重编译必然改变**，导致 TCC 系统授权（辅助功能等）跨构建失效。显式指定 identifier 规则后，DR 不再随构建漂移，授权跨版本持续有效。

代价与边界：

- 校验从"精确到字节"放宽为"精确到标识符"（自用与信任链可控场景可接受）
- 从旧版迁移需一次性执行 `tccutil reset Accessibility com.deepseek-ai.dsh-desktop` 并在系统设置重新勾选，此后永久稳定
- **它不能替代 Developer ID + 公证**：对陌生下载者，Gatekeeper 依然会拦截 ad-hoc 应用

## 分发（GitHub 社区做法）

推荐主线是一键安装脚本（脚本位于仓库根 `install.sh`）：

```bash
curl -fsSL https://raw.githubusercontent.com/iiiiiei/DSH-MacOS/main/install.sh | bash
```

原理与约定：

- curl 下载的文件**不带隔离标记**，Gatekeeper 全程不介入，ad-hoc 签名直接可用
- 脚本命中 Release 最新版的固定资产名 **`DSH MacOS Desktop.zip`**（URL 中空格编码为 %20）
- zip 内根级必须是 `DSH Desktop.app`
- 打包命令：

```bash
ditto -c -k --keepParent "build/DSH Desktop.app" DSH-MacOS-Release.zip
# 重命名为 DSH MacOS Desktop.zip 后作为 Release 资产上传
```

可选补充：自建 Homebrew tap（仓库名必须为 `homebrew-*`，这是 brew 的硬性解析规则）获得 `brew search` 可发现性；对陌生下载者的无摩擦体验则需 Developer ID + 公证（未采用）。

## 校验与排障

| 检查 | 命令 |
|---|---|
| 验证签名与 DR | `codesign -dv -r- "build/DSH Desktop.app"` |
| DR 应显示 | `designated => identifier "com.deepseek-ai.dsh-desktop"` |
| SwiftBridging 报错 | 确认 vfsoverlay 未被改坏；`rm -rf .build/toolchain-fix` 后重试 |

`.build/` 为中间产物目录，可安全删除，构建时重建。

---

免责声明见仓库 [README](https://github.com/Farverge/DSH-MacOS/blob/main/../../README.md#免责声明)

## 附：install.sh 与三段式安装

发布仓库根目录的 `install.sh` 同时是安装器与体检器：无参数时执行「环境预检 → 下载安装 → 状态回馈」三段式流程；`doctor` 子命令执行只读体检，`--fix` 触发白名单安全修复。完整检查项与 agent 集成示例见 [[Doctor]]。

---

## 更新机制


本应用有两个独立更新入口，都在 **设置 → 关于**。

---

## 1. DSH 后端更新（核心）

**入口**：设置 → 关于 → **检查 DSH 更新**

### 准确流程

1. **联网查询** `@deepseek-ai/dsh@latest`（npm view，纯查询，不停服、不下载）
2. **无新版** → 提示"已是最新版本"，结束
3. **有新版** → 弹确认框；点「现在更新并重启」后依次执行：
   - 镜像源拉取最新 dsh（registry.npmmirror.com，PTY 实时进度，后台进程不受关窗影响）
   - 完整性校验（退出码 + 版本号合规 + package.json 存在）
   - 清理 `~/.npm/_npx` 旧/残缺缓存——**使用中的目录一律跳过**：包括当前解析命令指向的目录、以及任何运行中进程命令行引用的目录（保护终端侧并行会话）
   - 停掉旧服务器 → 冷启动新后端
4. 任一步失败都不碰现有服务器，继续运行旧版
5. 更新进行中退出应用有 `isUpdating` 保护，不会误杀刚换上的新后端

### 桥接版本显示的生效时机

更新后的首次冷启动会让桥接插件重新加载，设置页「桥接信息」即显示真实后端版本（如 `dsh v0.1.1-rc.2`）。仅重启桌面应用而后端存活（attach）时不会刷新插件，属预期。

## 2. 应用本体更新（DSH Desktop）

- 重新运行一键安装命令即可覆盖到最新版：

```bash
curl -fsSL https://raw.githubusercontent.com/Farverge/DSH-MacOS/main/install.sh | bash
```

- 或到 [Releases](https://github.com/Farverge/DSH-MacOS/releases) 手动下载 `DSH.MacOS.Desktop.zip`
- 应用内「检查应用更新」读取 GitHub Releases 最新 tag 与本地版本比对，只提示不自动安装；需仓库已有 Release

### 权限说明

本项目采用稳定化 ad-hoc 签名（identifier Designated Requirement），**正常情况下升级不影响系统授权**。若从极早期版本升级后遇到辅助功能类授权失效，执行一次：

```bash
tccutil reset Accessibility com.deepseek-ai.dsh-desktop
```

然后到系统设置重新勾选 `/Applications` 里的 DSH Desktop.app 即可，此后跨版本永久稳定。

## 3. 排障

| 现象 | 处理 |
|---|---|
| "检查 DSH 更新"查询失败 | 确认能访问 npm registry 与镜像源 |
| "检查应用更新"请求失败 | 仓库需已有 Release |
| 更新很久没动静 | 观察进度区；镜像源偶发慢属正常，稍等或重试 |
| 更新后服务器没自动起来 | 菜单「启动服务器」，或走设置重试一次检查更新 |

---

免责声明见仓库 [README](../../README.md#免责声明)

---

## 安全与风险


本页汇总 dsh 上游的安全事件事实、本项目的安全边界设计，以及给使用者的加固清单。

## 上游事件：Web 控制平面无认证层

**来源**：[deepseek-ai/deepseek-harness 官方讨论 #853](https://github.com/deepseek-ai/deepseek-harness/discussions/853)（2026 年公开），奇安信等多家安全厂商与媒体跟进报道（如 [Pandaily](https://pandaily.com/qianxin-discloses-critical-rce-flaw-deepseek-harness-aug2026)、[C114](http://www.c114.net.cn/industry/114871.html)）。

核心事实：

- `dsh web` 的控制平面基于 node:http 明文服务，**没有任何认证层**——无 token、无 cookie、无 TLS
- 唯一的 Host/Origin 栅栏被上游源码自述为"不是认证层"；它只能挡住浏览器侧的跨站攻击（跨站 Origin、伪造 Host / DNS rebinding、`sec-fetch-site: cross-site` 均实测被拦）
- 已验证影响 `@deepseek-ai/dsh@0.1.0-rc.6`：绕过栅栏后可未经身份验证执行本地/远程代码
- 上游建议定级：默认回环部署 **High**；绑定非回环接口 **Critical**（CWE-306 缺失认证、CWE-749 暴露危险方法）

## 本项目的安全边界

DSH Desktop 在此背景下做了三层收敛：

1. **固定回环绑定**：后端始终以 `127.0.0.1:3080` 启动，应用不提供任何改绑公网接口的选项——公网暴露面在架构上不存在
2. **attach 身份校验**：接管既有实例前要求「HTTP 200 + 根页面含官方启动标记」双重确认，不会把同端口的陌生服务误当后端接管
3. **更新链完整性**：后端更新走镜像拉取 → 退出码与版本号合规校验 → 清理旧缓存后才切换，失败不碰旧版；及时跟上游安全修复是默认路径

## 使用者加固清单

- ❌ **绝不把 3080 端口暴露到回环之外**：不做路由器端口映射、不用 frp/ngrok 等隧道转发它、不绑 0.0.0.0。确需远程访问，自行叠加带认证的反向代理与 TLS，并自担风险
- ✅ 保持后端最新：设置 → 关于 → 检查 DSH 更新（上游修复会随新版本到达）
- ✅ 与任何本地服务一样，本机恶意程序理论上可访问回环端口——保持常规 macOS 安全习惯（不运行不可信软件）
- ℹ️ 关注上游仓库的安全公告与讨论区，重大事件会在本页同步

## 事件时间线速览

| 时间 | 事件 |
|---|---|
| 2026-08 | 第三方安全审计公开（讨论 #853）：0.1.0-rc.6 验证未认证 RCE，定级 High/Critical |
| 2026-08 | 奇安信披露，媒体跟进报道；社区出现 dsh-guard 等防护方案 |
| 持续 | DSH Desktop 固定回环绑定不受公网暴露面影响；请保持后端为最新版本 |

---

> 免责声明见[主仓库 README](https://github.com/Farverge/DSH-MacOS#免责声明)。本页仅为安全信息汇总，不构成安全担保。

---

## 体检命令 Doctor


`install.sh` 同时是安装器与体检器。本文档说明三段式安装流程、doctor 检查项全表、`--fix` 白名单，以及把体检报告交给 AI agent 自动处理的集成方式。

## 三段式安装

无参数执行时，脚本按三段推进：

### ① 环境预检

| 检查项 | 判定 | 失败行为 |
|---|---|---|
| macOS 版本 ≥ 13 | FAIL 阻断 | 提示升级系统 |
| CPU 架构 | 信息展示 | — |
| Node.js 是否存在 | WARN 不阻断 | 给出 `brew install node` 指引 |
| curl / unzip / ditto 工具链 | FAIL 阻断 | 提示缺失项 |
| 既有安装版本检测 | 信息展示 | 升级场景自动识别 |
| 端口 3080 占用状况 | WARN 提示 | 说明运行时将走 attach 接管 |

### ② 下载安装

- 从 Releases 最新版拉取固定资产 `DSH.MacOS.Desktop.zip`
- 校验包内根级存在 `DSH Desktop.app`
- 若检测到正在运行的实例：先温和退出（osascript quit，3 秒宽限），退出失败则提示"下次重启生效"
- 原子替换 `/Applications`（不可写时回退 `~/Applications`）

### ③ 状态回馈

- 自动启动应用
- 15 秒内逐秒探测后端就绪（HTTP 200）
- 输出人读结论 + **KEY=VALUE 摘要行**

## doctor 子命令

```bash
curl -fsSL https://raw.githubusercontent.com/Farverge/DSH-MacOS/main/install.sh | bash -s -- doctor
# 追加 --fix 执行白名单内的安全修复：
... | bash -s -- doctor --fix
```

### 检查项全表

| # | 检查项 | 数据来源 | 失败表现 |
|---|---|---|---|
| 1 | macOS 版本 | sw_vers | <13 标红 |
| 2 | 应用安装位置与稳定化签名 DR | codesign -dv -r- | 未安装 / DR 未命中标红 |
| 3 | Node.js 版本 | command -v node | 缺失标红并给安装指引 |
| 4 | 端口 3080 监听进程 | lsof | 无监听 → 黄色提示 |
| 5 | 后端身份（__DSH_BOOT__ 标记）+ HTTP 健康 | curl 探测 | 被陌生进程占用 → 标红并给 pid |
| 6 | 桥接接口 /api/desktop/status | curl | 有后端时展示明细 JSON |
| 7 | npx 缓存中 dsh 副本数 | find ~/.npm/_npx | 信息展示 |
| 8 | 失效的命令解析缓存 | defaults read + 可执行位校验 | 失效标黄 |

### --fix 白名单

默认 doctor **只读**。`--fix` 仅执行以下安全修复：

- 清理失效的命令解析缓存（`resolvedServerCommand` / `resolvedServerCommandSource`）——当缓存指向的可执行文件已不存在时删除，下次启动自动重新解析

明确**不做**的事：不杀任何进程、不改 TCC 权限、不动 ~/.dsh 用户数据。超出白名单的问题会输出具体修复建议（含可直接复制的命令）。

## agent 集成示例

体检报告末尾输出机器可解析的 KEY=VALUE 行，例如：

```text
OS_VERSION=15.2
APP_PATH=/Applications/DSH Desktop.app
NODE_VERSION=v26.5.0
BACKEND_HEALTHY=1 BACKEND_PID=19977
NPX_COPIES=1
DOCTOR_MODE=read_only
```

把整份报告直接发给 AI agent 并附一句"请根据体检报告修复所有异常"，即可完成无人值守运维。典型自动化路径：

1. agent 解析 `BACKEND_HEALTHY=0 PORT_SQUATTER_PID=1234` → 向用户确认后执行 `kill 1234`
2. agent 解析 `STALE_RESOLVE_CACHE=1` → 重跑带 `--fix` 的体检
3. agent 解析 `NODE_MISSING=1` → 引导用户安装 Node.js 后复检

## 相关页面

- [[Security]]：为什么要关注端口身份与健康度
- [[Update]]：体检发现旧版后端时的升级路径

---

## 常见问题 FAQ


## 启动与服务器

### 找不到 dsh 命令 / 启动报错
- 保持默认启动命令 `dsh --profile web`；六级解析链会兜底到 npx 缓存或绝对 npx
- 确认已安装 Node.js（终端 `node -v` 有输出）
- 修改过启动命令的话注意：解析缓存与配置来源绑定，改完即时按新命令解析

### 点了"启动服务器"但一直"启动中…"
- 首次冷启动需要拉取依赖，耐心数秒
- `lsof -iTCP:3080 -sTCP:LISTEN` 查看 3080 占用

### 端口被占用
应用会先做身份校验（HTTP 200 + 官方启动标记）：确实是 DSH 实例则 attach（视为外部实例，退出时不带走，「停止服务器」菜单自动禁用）；陌生服务不会被误认。废弃进程手动清理：

```bash
lsof -iTCP:3080 -sTCP:LISTEN   # 找 PID
kill <PID>
```

### 页面白屏 / 加载失败
菜单 → 刷新页面；断连时页面顶部会出现横幅自动重试，页面内容保留不丢。

### 折叠侧栏按钮位置不对 / 动画卡顿
确认使用 v1.0.0+ 的 overlay（v3 及以上为纯 CSS 方案），刷新页面即可生效。

## 通知

### 系统设置里没有 "DSH Desktop"
启动过应用即会触发授权请求；若曾拒绝，去 系统设置 → 通知 恢复。可用菜单「发送测试通知」验证通道。

## 辅助功能权限（高级用户）

本项目采用稳定化 ad-hoc 签名（identifier DR），正常使用无需任何辅助功能授权。仅当你主动授予过（例如用 AppleScript 自动化测试）且遇到"条目勾选却无效"：执行一次 `tccutil reset Accessibility com.deepseek-ai.dsh-desktop` 后重新勾选 `/Applications` 的应用本体即可，此后跨构建稳定。（历史上 ad-hoc 默认签名时代存在 cdhash 漂移导致的失效，v1.0.0 已根治。）

## 分发与安装

### 一键安装命令是什么
```bash
curl -fsSL https://raw.githubusercontent.com/Farverge/DSH-MacOS/main/install.sh | bash
```
curl 安装不带隔离标记，无 Gatekeeper 拦截。浏览器下载 zip 的用户如遇"已损坏"，可移除隔离属性后再打开。

### 升级会丢系统权限吗
不会。稳定化签名保证辅助功能等授权跨版本有效。

## 菜单栏插件（DSH Launcher）

### 设置了"菜单栏插件"但没出现
未安装 DSH Launcher（独立仓库，可选装），或安装后未重新检测。不装不影响任何功能。

## 其它

### 想知道正在用的 dsh 版本
设置 → 关于 → DSH 版本（本地解析链读取）；装了桥接插件时状态区也会显示。

### 如何停掉后台的 dsh
由应用启动的后端：菜单「停止服务器」。外部实例请 `lsof -iTCP:3080 -sTCP:LISTEN` 按 PID 处理（应用内按钮对外部实例是禁用的，这是有意设计）。

### 卸载
Cmd+Q 退出 → 删除 `/Applications/DSH Desktop.app` → （若装了）删除 `~/Library/Application Support/DSH Launcher.app` → `killall Dock` 刷新残留图标。后端数据位于 `~/.dsh/`，如需彻底清理请一并处理。

---

Need more? 参见 [Usage](Usage.md) · [Update](Update.md) · [Architecture](Architecture.md)

## 一键安装会检查什么

安装脚本分三段执行：环境预检（macOS 版本/架构/Node.js/工具链/既有安装/端口占用）→ 下载安装（温和退出旧实例后替换）→ 状态回馈（自动启动 + 后端就绪探测 + KEY=VALUE 摘要）。详见 [[Doctor]]。

## 如何给本机做应用体检

```bash
curl -fsSL https://raw.githubusercontent.com/Farverge/DSH-MacOS/main/install.sh | bash -s -- doctor
```

覆盖系统版本、应用签名 DR、Node.js、端口身份与健康、桥接接口、npx 缓存副本数、失效解析缓存等项；报告末尾附 KEY=VALUE 行，可直接发给 AI agent 自动处理。追加 `--fix` 执行白名单内的安全修复。详见 [[Doctor]]。

## 上游安全事件是什么情况

dsh 官方 Web 控制平面无内置认证层，公网暴露存在未认证代码执行风险（上游讨论 #853，奇安信等报道）。本项目固定绑定 127.0.0.1 回环地址，不受公网暴露面影响；请勿自行改绑或端口转发。详见 [[Security]]。

---

## 版本历史 Changelog


## v1.0.0

首个公开版本。

### 功能

- 原生 macOS 外壳（SwiftUI / AppKit，应用本体约 850 KB）+ WKWebView 内嵌官方 Web GUI
- dsh 后端进程托管：attach 探测 → spawn 前唯一性复查 → 六级命令解析链（来源绑定缓存）→ 双频健康轮询 → 优雅停止（terminate + 超时 SIGKILL）
- attach 身份双重校验（HTTP 200 + 根页面 `__DSH_BOOT__` 官方标记），外部实例退出时不带走、「停止服务器」菜单自动禁用
- 断连韧性：瞬时断连保留 WebView 与 SPA 会话位置，页内横幅提示自动重试；手动停止/进程崩溃仍回状态面板
- 桌面布局 overlay v3（纯 CSS）：红绿灯锚定 (23,23)、折叠态 86px 外壳列 + 36px 内容盒居中、logo 行对齐顶栏底线；选择器只依赖官方字面量 data 属性（`data-sidebar-collapsed` 等）、槽位锚点（`data-slot="sidebar"`）与语义类名，抗官方重建；尊重系统减少动态效果设置
- 会话导出拦截：原生下载至 `~/Downloads` + UserNotifications 通知 + Finder 定位
- 原生通知通道：启动预请求授权；前台横幅展示
- DSH 后端更新链：联网查询 → 确认 → 镜像源拉取（PTY 实时进度）→ 完整性校验 → 清理旧/残缺缓存 → 停服 → 冷启动；`isUpdating` 防误杀；清理前保护自身与终端侧使用中的 npx 缓存目录
- 桥接插件 dsh-desktop-bridge（源码随仓库 `bridge/`，部署副本位于 `~/.dsh/profiles/node_modules/`）：status 路由供设置页展示（pid / 版本 / 运行时长），notify 路由为生态预留；版本字段经模块解析报告真实后端版本
- 可选菜单栏插件（DSH Launcher，独立仓库）：按 bundleID 精确检测、启停管理
- 稳定化 ad-hoc 签名（identifier Designated Requirement）：辅助功能等系统授权跨构建持续有效
- 一键安装脚本 `install.sh`：curl | bash，下载最新 Release 安装并启动（无隔离标记、无 Gatekeeper 拦截）

### 修复（相对开发期中间版本的演进记录）

- 启动命令解析缓存绑定配置来源：修改「启动命令」立即生效，不再被旧缓存绑架
- `stop()` 延迟 SIGKILL 以进程实例身份比对：3 秒窗口内重启不会误杀新后端
- WebView Coordinator 两处块观察者 token 存储并在 deinit 移除，消除重建泄漏
- attach 探测返回后复查进程归属，杜绝把自启服务器误标为外部实例（退出孤儿问题）
- 折叠动画改用可插值的对称内边距方案（替代不可插值的限宽跳变），消除控件闪现感
- 桥接明细移出 `@Published`：消除秒级 objectWillChange 空转，修复「窗口菜单展开期间原生项被渐进裁剪」的系统级症状
- 命令解析首 token 单次替换：`dsh --tag dsh` 类命令不再被误改
- `isDSHInstance` 采用 lossy 解码，64KB 截断多字节字符不再导致身份误判

### 已知边界（有意保留 / 记录在案）

- `stopAndWait()` 在主线程忙等 ≤4s（仅更新收尾与退出路径调用）
- 更新锁占用期间按钮静默忽略重复点击
- 启动命令经 zsh 执行属用户可信输入，未做 argv 边界拆分
- 折叠态新建会话按钮悬停为 12px 圆角方块（官方样式原样保留）
- 折叠态鲸鱼图形含 2px 视觉配重位移（可在 overlay 中调整）

---

许可：MIT · 免责声明见仓库 README

---

> **免责声明（简版）**：本项目为独立社区开源项目，非 DeepSeek 官方出品，与官方无隶属或背书关系；按"现状"提供，使用风险由使用者自担。完整条款见[主仓库 README](https://github.com/Farverge/DSH-MacOS#免责声明)。
