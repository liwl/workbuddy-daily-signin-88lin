# WorkBuddy 每日签到助手

自动领取 WorkBuddy 桌面端每日签到积分与成长中心奖励（Buddy 旅行礼物、连登兑换、盲盒抽奖、任务奖励、断登补签）。读取本机已登录凭据，零内置密钥，幂等防重复，支持 AI 自动化与系统级静默两种定时模式。

> 核心脚本来自 88lin 的 MIT 开源项目 [workbuddy-auto-signin](https://github.com/88lin/workbuddy-auto-signin)，本仓库在其基础上补充了面向 WorkBuddy 的触发描述、自检验证流程与定时配置指引。版权归原作者，详见 `LICENSE-ORIGINAL`。

## 快速安装

### 方式一：直接对 WorkBuddy 说（推荐）

把下面这行发给 WorkBuddy：

```
帮我安装这个 skill：https://github.com/liwl/workbuddy-daily-signin-88lin
```

### 方式二：手动安装

```bash
git clone https://github.com/liwl/workbuddy-daily-signin-88lin.git
# 把整个目录复制到 ~/.workbuddy/skills/ 下
cp -r workbuddy-daily-signin-88lin ~/.workbuddy/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/liwl/workbuddy-daily-signin-88lin.git
Copy-Item -Recurse workbuddy-daily-signin-88lin "$env:USERPROFILE\.workbuddy\skills\"
```

## 前置条件

- 已安装并登录过 WorkBuddy 桌面端（脚本靠本机登录态鉴权）
- 本机有 Python 3（任意版本，仅用标准库，无需 `pip install`）

## 三步验证

```bash
python scripts/signin.py doctor    # 离线自检：凭据格式 + 运行时能力
python scripts/signin.py status    # 只读：验证解密与服务端认证
python scripts/signin.py auto      # 手动跑一次：签到 + 成长中心
```

`doctor` 出现 `AUTH_READY`、`status` 返回 HTTP 200 / `code: 0` 即就绪。`result` 为 `SUCCESS`（已领取）或 `ALREADY`（今日已签、幂等跳过）都属正常。

## 定时自动签到

两种模式任选其一，完整命令与排错见 [`references/commands-and-setup.md`](references/commands-and-setup.md)。

| 模式 | 平台 | 特点 |
|---|---|---|
| **A · AI 自动化** | Win / macOS / Linux | 用 WorkBuddy 自动化每天 00:05 触发，汇报 JSON 的 `report`；每次消耗一次模型调用 |
| **B · 系统级静默（推荐）** | Win / macOS | 系统定时器直接跑脚本，零 Token、无窗口、写 `signin.log` |

推荐「每天 00:05 签到 + 每 4 小时轮询补签」组合，避免关机/睡眠错过当天唯一签到机会；接口幂等，不会重复领取。

## 安全说明

- 零内置密钥，只读运行者本人本机的 WorkBuddy 登录凭据；令牌仅在内存中用于向官方后端鉴权，不打印、不落盘、不外传。
- 请求默认仅发往 `copilot.tencent.com` / `www.workbuddy.ai`，endpoint 强制 HTTPS 与格式校验。
- 多账号凭据快照 `accounts/`（若使用）属敏感文件，禁止提交 git 或分享。
- 签到接口为逆向所得，腾讯改版可能失效；更新以[原仓库](https://github.com/88lin/workbuddy-auto-signin)为准。

## 目录结构

```
workbuddy-daily-signin-88lin/
├── SKILL.md                          # 技能定义
├── README.md                         # 本文件
├── LICENSE-ORIGINAL                  # 原项目 MIT 许可证
├── scripts/signin.py                 # 核心脚本（单文件，标准库）
└── references/commands-and-setup.md  # 全部命令、定时配置、排错
```

## 致谢

[88lin/workbuddy-auto-signin](https://github.com/88lin/workbuddy-auto-signin)（MIT）
