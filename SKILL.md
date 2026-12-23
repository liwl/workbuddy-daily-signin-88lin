---
name: workbuddy-daily-signin-88lin
display_name: WorkBuddy 每日签到助手
display_name_en: WorkBuddy Daily Sign-in
description: 自动领取 WorkBuddy 桌面端每日签到积分与成长中心全部奖励（Buddy 旅行礼物、连登兑换、盲盒抽奖、任务奖励、断登补签）。读取本机已登录凭据，零内置密钥，幂等防重复，支持 AI 自动化与系统级静默两种定时模式。当用户提到 WorkBuddy 签到、每日领积分、Buddy 加油站、自动签到、连签、成长中心奖励时使用此技能。
description_zh: 自动领取 WorkBuddy 每日签到积分与成长中心奖励，读本机登录态、零密钥、幂等，支持两种定时模式。
description_en: Auto-claim WorkBuddy daily check-in credits and growth-center rewards using the local login session, no embedded keys, idempotent, with two scheduling modes.
examples_zh:
- "帮我每天自动领 WorkBuddy 签到积分"
- "配置一下 WorkBuddy 自动签到和成长中心奖励"
- "查一下我今天 WorkBuddy 签到领了多少积分"
examples_en:
- "Set up daily auto check-in for WorkBuddy credits"
- "Configure WorkBuddy auto sign-in with growth rewards"
- "Check today's WorkBuddy check-in credits"
version: 1.0.0
author: 88lin（原项目 MIT 开源，整合发布）
---

# WorkBuddy 每日签到助手

## 概述

本技能自动领取 WorkBuddy 桌面端的每日签到积分与成长中心奖励。核心是单文件 Python 脚本 `scripts/signin.py`（仅标准库，无需 pip install），只读取本机已登录的 WorkBuddy 凭据，零内置密钥，幂等安全。

签到接口会从桌面端逆向而来，腾讯改版后可能失效；更新以原仓库为准。

## 前置条件

- 已安装并登录过 WorkBuddy 桌面端（登录后自动写出凭据文件，脚本靠它鉴权）
- 本机有 Python 3（任意版本，无需第三方包）
- 明文凭据用 Python 处理；新版加密凭据（`sym-v1 / suite 1`）由本机客户端自带运行时在隐藏子进程中解密，只通过内存返回令牌，不落盘明文

## 安全与合规（必须遵守）

- 本技能基于 88lin 的 MIT 开源项目整合发布，核心脚本版权归原作者。分发时保留 `LICENSE-ORIGINAL` 与本文件的署名声明，不得移除。
- 只读取运行者本人本机的登录凭据，不收集、不上传、不打印令牌。
- `accounts/` 目录若存在，是本机凭据副本，禁止提交 git、同步网盘或分享。
- 签到属于账号个人行为，不代他人操作、不绕过平台风控。

## 工作流程

### 步骤 1：定位脚本与 Python

脚本路径为本 skill 目录下的 `scripts/signin.py`。确认 Python 命令：Windows 通常 `python`，macOS/Linux 通常 `python3`（各跑一次 `--version`，哪个有输出用哪个，下文记作 `<python>`）。

### 步骤 2：先自检，再只读验证

顺序执行，确认本机环境可用后再谈自动签到：

```bash
<python> scripts/signin.py doctor    # 离线自检：凭据格式 + 运行时解密能力，不解密、不联网
<python> scripts/signin.py status    # 只读：解密 + 服务端认证，确认能读到签到状态
```

判定：`doctor` 出现 `AUTH_READY` 且 `status` 返回 HTTP 200 / `code: 0` 即为就绪。若 `needs_attention` 为 true，按 `references/commands-and-setup.md` 的排错表处理，不要继续配置定时。

### 步骤 3：手动跑一次确认

```bash
<python> scripts/signin.py auto
```

输出 JSON 里 `report` 字段是一行中文汇报。`result` 为 `SUCCESS`（本次领到）或 `ALREADY`（今日已签、幂等跳过）都属正常。确认无误后再配置定时。

### 步骤 4：配置定时任务（两种模式任选）

**模式 A · AI 自动化（跨平台）**：用 WorkBuddy 自动化每天 `00:05` 触发，提示词让 AI 运行 `<python> <signin.py 绝对路径> auto` 并汇报 JSON 的 `report` 字段；每次消耗一次模型调用。详见 `references/commands-and-setup.md`。

**模式 B · 系统级静默（Windows / macOS，推荐）**：用系统定时器直接跑脚本，零 Token、无窗口。Windows 用仓库的 `install-windows.ps1` 注册 `WorkBuddyAutoSignin`（每天 00:05）与 `WorkBuddyGrowthPoll`（每 4 小时补签）两个任务；macOS 用 plist 模板配 launchd。完整命令、权限与卸载方法见 `references/commands-and-setup.md`。

推荐「每天 00:05 签到 + 每 4 小时轮询补签」组合——轮询会在未签时补签，避免关机/睡眠错过当天唯一签到机会，且接口幂等不会重复领取。

## 执行原则

- 任何领取动作前先跑 `doctor`、`status` 验证；失败时如实报告，不重试超过 1 次。
- 汇报时转述 JSON 的 `report` 字段即可，不要输出令牌或完整接口响应。
- 出现 `update_hint` 时提示用户更新脚本到原仓库最新版。
- 用户要求停止/卸载时，Windows 用 `uninstall-windows.ps1`，macOS 卸载对应 launchd 任务，不残留定时任务。

## 资源

- `scripts/signin.py`：核心脚本（单文件，MIT，原作者 88lin）
- `references/commands-and-setup.md`：全部命令、输出字段、两种定时模式配置、工作原理、排错
- `LICENSE-ORIGINAL`：原项目 MIT 许可证

## 出处与致谢

核心脚本来自 88lin 的开源项目 `https://github.com/88lin/workbuddy-auto-signin`（MIT）。本技能在其基础上补充了面向 WorkBuddy 的触发描述、自检验证流程与两种定时配置指引。签到接口为逆向所得，稳定性依赖原项目维护。
