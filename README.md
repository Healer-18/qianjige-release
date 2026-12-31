<div align="center">

<img src="./assets/qianji-logo.png" width="128" height="128" alt="千机阁 Logo" />

# 千机阁 · QianJi Studio 官方发布与自动更新中心

**跨平台多 AI 账号隔离、代理分流、官方 API 双模对话与自媒体矩阵桌面工作台**

[![Latest Release](https://img.shields.io/badge/最新版本-v2.2.0-2563eb?style=flat-square)](https://github.com/Healer-18/qianjige-release/releases/latest)
[![Platform](https://img.shields.io/badge/支持系统-Windows%20(.zip%20%2F%20.exe)%20%7C%20macOS%20(arm64%20%2F%20x64)-e11d48?style=flat-square)](https://github.com/Healer-18/qianjige-release/releases/latest)
[![Source Repo](https://img.shields.io/badge/源码与问题反馈-Healer--18%2Fqianjige-16a34a?style=flat-square)](https://github.com/Healer-18/qianjige)

[下载最新安装包 (v2.2.0)](https://github.com/Healer-18/qianjige-release/releases/latest) · [界面预览](#界面实拍预览) · [外部请求清单](#隐私与外部网络请求) · [安全与权限说明](./docs/SECURITY-AND-IPC.md) · [详细使用说明书](./docs/使用说明书.md)

</div>

---

## 仓库说明

- 本仓库（`Healer-18/qianjige-release`）仅用于发布 **千机阁官方双端安装包、使用说明书、截图与在线更新配置（`version.json`）**，不含源代码。
- 源代码、CI 校验、测试与问题反馈请前往：**[Healer-18/qianjige](https://github.com/Healer-18/qianjige)**。

---

## 下载与安装（v2.2.0）

> [!NOTE]
> **自动更新与覆盖升级**：软件会在启动后、后台每 30 分钟及窗口聚焦（距上次检测 ≥ 15 分钟）时自动检查更新并弹出升级提醒；覆盖安装会保留现有本地数据目录中的账号配置、登录状态与偏好设置（建议重大升级前先在软件内导出一次加密备份）。  
> **未签名说明**：当前社区版安装包暂未接入商业代码签名与 Apple 公证。下载安装前请确认来源为本官方发布页。

| 适用系统 | 推荐下载文件 | 说明 |
| :--- | :--- | :--- |
| **Windows 10 / 11（免安装压缩包）** | [QianJiGe-Win-2.2.0-x64.zip](https://github.com/Healer-18/qianjige-release/releases/download/v2.2.0/QianJiGe-Win-2.2.0-x64.zip) | 解压后双击 `千机阁.exe` 运行 |
| **Windows 10 / 11（标准安装版）** | [QianJiGe-Setup-2.2.0.exe](https://github.com/Healer-18/qianjige-release/releases/download/v2.2.0/QianJiGe-Setup-2.2.0.exe) | 含桌面快捷方式与安装向导 |
| **macOS Apple Silicon（M1~M4）** | [QianJiGe-Mac-2.2.0-arm64.dmg](https://github.com/Healer-18/qianjige-release/releases/download/v2.2.0/QianJiGe-Mac-2.2.0-arm64.dmg) | 拖入「应用程序」后运行 |
| **macOS Intel 芯片** | [QianJiGe-Mac-2.2.0-x64.dmg](https://github.com/Healer-18/qianjige-release/releases/download/v2.2.0/QianJiGe-Mac-2.2.0-x64.dmg) | 拖入「应用程序」后运行 |

---

## v2.2.0 主要更新

1. **自动更新推送弹窗**：启动、每 30 分钟后台及窗口聚焦自动检测 3 个更新源（`raw.githubusercontent.com`、`api.github.com`、`cdn.jsdelivr.net`），无需手动点击检测即可主动提醒升级；顶栏右侧常驻新版本胶囊。
2. **安全边界收紧**：IPC 三级权限校验与脱敏审计日志；本地 MCP 令牌加密存储、状态不返明文、只读/控制两级分离与一键轮换/吊销；`sing-box` 与 `mihomo` 内核构建下载强制 SHA-256 校验；备份支持可选 `scrypt + AES-256-GCM` 口令加密；GitHub 外部技能先审查风险再确认导入。
3. **工程化与可排查性**：新增核心链路冒烟测试、提交级 CI、`package-lock.json` 与 `npm ci` 构建；翻译缓存受 `50,000` 条与 `12 MB` LRU 上限治理；提供一键复制脱敏诊断报告与导出诊断日志；应用、MCP、`version.json` 与文档版本统一为 `v2.2.0`。

---

## 界面实拍预览

![千机阁工作台与官方协议直连对话窗](./docs/screenshots/01-workspace.png)

![千机阁暗夜液态玻璃与主题切换菜单](./docs/screenshots/05-liquid-dark.png)

<table>
  <tr>
    <td width="50%" align="center">
      <b>AI 专属群聊中心</b><br />
      <img src="./docs/screenshots/03-group-chat.png" alt="千机阁 AI 专属群聊中心" />
    </td>
    <td width="50%" align="center">
      <b>2D 赛博办公指挥中枢</b><br />
      <img src="./docs/screenshots/02-office-hub.png" alt="千机阁 2D 赛博办公指挥中枢" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>全局代理池 · sing-box &amp; Mihomo</b><br />
      <img src="./docs/screenshots/04-proxy-pool.png" alt="千机阁全局代理池与家宽雷达" />
    </td>
    <td width="50%" align="center">
      <b>内置使用说明书 &amp; 加密备份</b><br />
      <img src="./docs/screenshots/06-manual.png" alt="千机阁内置使用说明书" />
    </td>
  </tr>
</table>

---

## 隐私与外部网络请求

本地账号配置、Cookie、笔记与群聊记录保存在本机用户数据目录（Windows：`%APPDATA%\aihub-studio`），不含遥测上报。但网页翻译、IP 纯净度检测、订阅抓取、GitHub 技能导入、官方 API 直连与自动更新检测会按需访问对应外部地址，完整清单与风险提示见 **[SECURITY-AND-IPC.md](./docs/SECURITY-AND-IPC.md)**。

请仅在合法合规范围内使用本工具，并自行遵守目标平台服务条款。
