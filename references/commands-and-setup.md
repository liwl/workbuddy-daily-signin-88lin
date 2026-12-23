# 命令参考与定时任务配置

本文件是 `scripts/signin.py` 的完整命令与定时配置参考。核心脚本为单文件 Python（仅标准库，无需 pip install），依赖本机已登录的 WorkBuddy 桌面端凭据。

## 全部命令

在 skill 的 `scripts/` 目录下执行（`<python>` 用本机 `python` 或 `python3`）：

```bash
<python> signin.py doctor          # 离线自检：凭据格式 + 运行时解密能力，不解密、不联网
<python> signin.py status          # 只读：查今日签到状态（会触发解密 + 服务端认证，不领取）
<python> signin.py claim           # 仅领取今日签到（调试用，幂等）
<python> signin.py all             # 查状态 + 领取（调试用）
<python> signin.py auto            # 签到 + 成长中心全套，结果输出 JSON 到 stdout
<python> signin.py growth          # 只跑成长中心，不签到
<python> signin.py silent          # 同 auto，输出写入 signin.log（配合定时任务静默运行）
<python> signin.py silent-poll     # 轮询：未签才补签 + 成长中心，空跑不写日志（配合定时轮询）
```

多账号命令（可选）：

```bash
<python> signin.py bind <账号名> [--from <凭据文件>] [--force]   # 绑定账号凭据快照
<python> signin.py accounts                                       # 列出已绑定账号
<python> signin.py use <账号名>                                   # 切换当前账号
<python> signin.py unbind <账号名>                                # 解绑
<python> signin.py auto --account <账号名>                        # 只跑指定账号
<python> signin.py auto --account current                         # 只跑客户端当前登录账号
```

## 输出 JSON 关键字段

| 字段 | 含义 |
|---|---|
| `result` | `SUCCESS` / `ALREADY` / `GROWTH` / `ERROR` / `EXPIRED` / `AUTH_REJECTED` 等 |
| `report` | 一行中文汇报，可直接转述给用户 |
| `today_credit` / `streak_days` / `total_credits` | 今日积分 / 连续天数 / 累计积分 |
| `growth` | 成长中心动作明细（旅行礼物、任务、连登兑换、盲盒、派 Buddy 等） |
| `needs_attention` | `true` 表示需要用户处理（登录态失效、凭据权限、格式不支持等） |
| `update_hint` | 出现兼容性提示时，建议用户更新脚本 |
| `exit code` | 0 成功；非 0 需关注（配合 `needs_attention` 判断） |

## 定时任务 · 模式 A：AI 自动化（跨平台 Win/macOS/Linux）

由 WorkBuddy 自动化定时触发，AI 跑脚本并汇报。每次消耗一次模型调用，产生一条聊天记录。

1. 拿到 `signin.py` 的绝对路径。
2. 确认 `<python>`：Windows 通常 `python`，macOS/Linux 通常 `python3`（各跑一次 `--version`，哪个有输出用哪个）。
3. 在 WorkBuddy 新建自动化：
   - 名称：`每日自动领 WorkBuddy 积分`
   - 计划：每天 `00:05`
   - 提示词：
     ```
     运行 <python> <signin.py 绝对路径> auto，
     把命令输出 JSON 里 report 字段的内容，直接一句话汇报给我。
     如果输出了 update_hint，也把更新和反馈建议告诉我。
     若 JSON 的 needs_attention 为 true 或退出码非 0，额外提醒我处理。
     ```
4. 想要成长中心轮询，再建一条：计划设为「每 4 小时」，提示词照抄上面（仍用 `auto`）。它会先查状态、未签才补，再跑成长中心。

## 定时任务 · 模式 B：系统级静默（Windows / macOS，零 Token）

系统定时器直接跑脚本，不经过 AI 模型，零 Token、无窗口、独立日志。

### Windows

仓库自带 `install-windows.ps1` / `uninstall-windows.ps1`（在 skill 的 scripts 目录同层可用）。安装前若脚本自动探测不到 `pythonw.exe`，把安装脚本顶部 `$ManualPythonw` 填成完整路径。

```powershell
powershell -ExecutionPolicy Bypass -File .\install-windows.ps1
```

它注册两个任务：

| 任务 | 频率 | 作用 |
|---|---|---|
| `WorkBuddyAutoSignin` | 每天 00:05 | 签到 + 成长中心，静默写 `signin.log` |
| `WorkBuddyGrowthPoll` | 每 4 小时 | 补签（未签才签）+ 成长中心全套 |

两个任务都零 Token、无窗口、关机错过后下次开机自动补跑。日志可用环境变量 `WORKBUDDY_SIGNIN_LOG` 覆盖路径。轮询任务只有真领到东西或出错才写日志。

- 提示「拒绝访问 / 0x80070005」：用登录 WorkBuddy 的同一 Windows 账号，以管理员身份重跑安装（提权只用于安装，任务仍以普通权限运行）。
- 查看日志：`Get-Content signin.log -Tail 5`（注意 PowerShell 默认按 GBK 读 UTF-8 会乱码，用记事本或 `-Encoding utf8`）。
- 卸载：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\uninstall-windows.ps1
  ```

### macOS

用仓库的 `install-qoder-macos.sh` 旁的 WorkBuddy plist 模板（`workbuddy-auto-signin.plist.example`），改绝对路径后用 launchd 加载。首次读取登录态可能弹钥匙串授权框，选「始终允许」。

## 工作原理（凭据解密）

WorkBuddy 桌面端登录后写出 JSON 会话文件 `workbuddy-desktop.info`。旧版 `accessToken` 是明文；新版为 `$wbEncrypted` 信封（`sym-v1 / suite 1`）。

脚本对受支持的加密信封，调用**本机客户端自带运行时**在隐藏子进程中解密（Electron 的 `-e` 内联 JS + 内存管道），只通过内存返回 access token，不落盘明文、不内置任何密钥。脚本不处理 refresh token，登录与续期仍由客户端负责。

支持的凭据来源：

| 来源 | 支持情况 |
|---|---|
| Windows / macOS 旧明文凭据 | 直接使用 |
| Windows / Linux CodeBuddy CLI 明文 | 自动探测 |
| Windows 新版字段加密 | 支持 `sym-v1 / suite 1`，已验证 5.6.2 / 5.7.3 / 5.8.3 / 5.13.2 |
| WorkBuddy AI 版（`workbuddy-desktop-ai.info`） | 用 AI 版自己的运行时解密 |
| 其他加密格式 / 无原生存储接口 | 明确返回 `AUTH_ERROR`，不发无效令牌 |

## 排错

| 现象 | 处理 |
|---|---|
| `doctor` 报 `RUNTIME_UNAVAILABLE` | 客户端版本过旧或路径异常，升级 WorkBuddy 后用 `WORKBUDDY_EXE` 指定可执行文件 |
| `status` 报 `AUTH_REJECTED` / `EXPIRED` | 客户端重新登录，或重新 `bind` 账号快照 |
| `PermissionError` 读凭据被拒 | 多为并发运行瞬时占用；关闭其他签到进程后重试，确保客户端已登录 |
| 中文日志乱码 | 用记事本或 `Get-Content -Encoding utf8`，非脚本问题 |
| 连签突然失效 | 客户端升级可能改了私有接口；先 `doctor` + `status` 验证，再更新脚本到最新版 |

## 隐私与安全

- 脚本只读本机登录凭据，零内置密钥，可安全分享。
- `accounts/` 目录是本机凭据副本，不要提交 git / 同步网盘 / 分享。
- 脚本从不打印令牌；`accounts` 命令只显示 uid 前 8 位。
- 签到接口为逆向所得，腾讯改版可能失效；更新以原仓库为准：`https://github.com/88lin/workbuddy-auto-signin`
