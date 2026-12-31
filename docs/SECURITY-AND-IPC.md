# 千机阁安全边界、IPC 权限表与外部请求说明（v2.2.0）

本文档与 `electron/security.cjs`、`electron/mcp-server.cjs`、`scripts/kernel-checksums.mjs` 及 `electron/translate-cache.cjs` 保持一致。

## 一、IPC 接口分级权限表

主进程通过 `assertTrustedIpcSender()` 校验调用方：仅允许应用自身的受信任窗口（`file://` 或本地开发地址 `localhost` / `127.0.0.1`）发起调用，拒绝 `<webview>` 访客页与外部网站。

| 权限等级 | 代表通道 | 保护策略 |
| :--- | :--- | :--- |
| `readonly` | `app:getMeta`、`app:checkUpdate`、`storage:load`、`proxy:detectLocalPorts`、`proxy:testAccount`、`purity:checkIp`、`mcp:status`、`mcp:getAuditLogs`、`skills:scan`、`system:getDiagnostics`、`system:getMemory`、`system:translate`、`system:translateBatch` | 校验调用方来源；不读写凭据、不执行系统操作 |
| `account` | `storage:save`、`storage:exportBackup`、`storage:importBackup`、`cookie:get`、`cookie:setMany`、`cookie:clear`、`proxy:apply`、`proxy:clearStorage`、`account:*`、`ai:protocolChat`、`webview:captureToClipboard`、`system:readClipboardText` | 校验调用方来源；Cookie 与备份操作写入脱敏审计日志 |
| `system` | `mcp:start`、`mcp:stop`、`mcp:rotateToken`、`mcp:revokeTokens`、`mcp:setPolicy`、`singbox:start`、`singbox:stop`、`proxy:fetchSubscription`、`skills:save`、`skills:previewGithub`、`skills:confirmGithubImport`、`skills:fetchGithub`、`skills:pickDir`、`launcher:launch`、`system:openPath`、`system:openExternal`、`system:createDesktopShortcut`、`system:exportDiagnostics`、`app:downloadAndInstallUpdate` | 校验调用方来源；全部操作写入脱敏审计日志（`security-audit.jsonl`） |

## 二、本地 MCP 两级令牌与安全策略

- 服务仅监听 `127.0.0.1:17890`，`serverInfo.version` 与 `package.json` 单一来源一致（当前 `2.2.0`）。
- 令牌通过 Electron `safeStorage` 加密存储于用户数据目录 `mcp-credentials.json`（文件权限 `0o600`）；无桌面凭据库环境时回退为本机派生密钥 `AES-256-GCM`。启动时自动清理旧版明文 `mcp-token.txt`。
- 状态接口 `mcp:status` 不返回令牌原文，仅返回是否已配置与脱敏掩码。
- **分级授权**：
  - 只读令牌（前缀 `qj_ro_`）：仅可调用 `list_accounts`、`get_singbox_status`、`list_groups`、`get_diagnostics`。
  - 控制令牌（前缀 `qj_rw_`）：除只读工具外，可调用 `wake_account`、`switch_proxy`、`send_prompt`。
- `send_prompt` 默认 `allowAutoSubmit: false`（仅填充不自动回车），支持账号白名单 `sendPromptWhitelist`；全部调用记录脱敏审计日志。
- 支持一键轮换（旧令牌立即返回 `401`）与吊销全部令牌。

## 三、外部网络请求清单与数据去向

虽然账号配置、Cookie、笔记与群聊记录仅保存在本机、软件不含遥测统计，但以下功能在启用时会向外部地址发起请求：

| 功能模块 | 目标地址 | 发送数据 | 触发条件与开关 |
| :--- | :--- | :--- | :--- |
| 自动网页翻译 | `translate.googleapis.com`、`clients5.google.com` | 当前网页待翻译文本片段 | 仅在开启「自动中文」或手动点击翻译时触发 |
| IP 纯净度检测 | `ipwho.is`、`ip-api.com` 及内置纯净度规则接口 | 当前检测节点的出口 IP | 仅在用户点击测速/检测纯净度或巡检时触发 |
| 代理订阅抓取 | 用户自行填入的订阅链接 | 请求头 | 仅在用户手动点击解析订阅时触发 |
| GitHub 技能导入 | `github.com`、`raw.githubusercontent.com` | 仅请求目标技能 URL | 仅在用户手动输入并审查导入时触发（上限 256 KB） |
| 官方 API 协议直连 | 用户自行配置的 AI 官方接口（如 Gemini / OpenAI / Anthropic / DeepSeek 等） | 用户输入的对话内容与用户自备 API Key | 仅在 AI 账号切到协议模式并发送消息时触发 |
| 自动更新检测 | `raw.githubusercontent.com/Healer-18/qianjige-release`、`api.github.com`、`cdn.jsdelivr.net` | 无个人数据，仅 GET 读取版本信息 | 启动后、后台每 30 分钟及窗口聚焦（距上次 ≥ 15 分钟）自动检查 |

## 四、本地数据存储、加密备份与翻译缓存治理

- 本地数据目录（Windows：`%APPDATA%\aihub-studio`）：包含账号配置（`aihub-studio-state.json`）、隔离分区（`Partitions/`）、Chrome 独立资料目录（`chrome-profiles/`）、加密 MCP 凭据（`mcp-credentials.json`）、脱敏审计日志（`security-audit.jsonl`）与翻译缓存（`translate-cache-v3.json`）。
- **备份加密**：导出备份支持设置口令，使用 `scrypt + AES-256-GCM` 封装；恢复时自动识别加密备份与老版本明文 JSON。未加密的 JSON 备份含账号与代理配置，请勿上传公开位置或发给他人。
- **翻译缓存上限**：`translate-cache-v3.json` 受条数上限 `50,000` 条与体积上限 `12 MB` 双重约束，采用 LRU 淘汰策略与原子写入。

## 五、安装包签名状态说明

- 当前开源社区版 Windows（`.exe` / `.zip`）与 macOS（`.dmg`）安装包暂未接入商业代码签名与 Apple 公证。
- 代理内核（`sing-box`、`mihomo`）在构建与下载脚本中强制执行固定官方 SHA-256 校验（`scripts/kernel-checksums.mjs`），校验失败立即中止。
- 安装前请核对来源为官方发布仓 `Healer-18/qianjige-release`。
