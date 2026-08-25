# Doctor（体检命令）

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
