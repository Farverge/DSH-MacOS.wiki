# DSH Desktop Wiki

DeepSeek Harness（`dsh`）的 macOS 社区桌面外壳 —— 完整文档中心。

> **定位声明**：社区项目，非 DeepSeek 官方出品，与官方无隶属、合作或背书关系。完整免责声明见[主仓库 README](https://github.com/Farverge/DSH-MacOS#免责声明)。

## 目录

| 页面 | 内容 |
|---|---|
| [[Architecture|架构]] | 四层薄壳架构全解：身份探测 attach、六级解析链、overlay v3 选择器策略、状态发布纪律、设计决策 |
| [[Build|构建]] | 从源码构建全流程、vfsoverlay 工具链修复、稳定化 ad-hoc 签名原理与迁移、发版资产约定 |
| [[Usage|使用]] | 安装、界面与菜单、设置逐项说明、通知、会话导出、插件、退出卸载 + 排障速查表 |
| [[Update|更新]] | 后端更新的准确执行顺序（拉取→校验→清缓存→停服→重启）、桥接版本生效时机、应用更新方式 |
| [[Security|安全与风险]] | 上游未认证 RCE 事件详情、本项目 127.0.0.1 边界、加固清单与事件来源 |
| [[Doctor|体检命令]] | install.sh 三段式安装详解、doctor 检查项全表、--fix 白名单、agent 集成示例 |
| [[FAQ]] | 启动/端口/页面/权限/分发等高频问题排查 |
| [[Changelog|版本历史]] | v1.0.0 功能清单、修复记录与已知边界 |

## 一键安装

```bash
curl -fsSL https://raw.githubusercontent.com/Farverge/DSH-MacOS/main/install.sh | bash
```

前提：macOS 13+、已安装 Node.js。三段式流程（环境预检 → 安装 → 状态回馈）详见 [[Doctor]]。

## 主仓库

https://github.com/Farverge/DSH-MacOS （README 含截图与快速上手）

---
许可：MIT · 免责声明见主仓库 README
