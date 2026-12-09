# GitHub Actions 部署清单（Trae 每日签到）

本仓库已自带 `.github/workflows/checkin.yml` 与 `.gitignore`，你只需按下面几步把它推到你自己的 GitHub 仓库并配好 Secret，即可每天自动签到。工作流文件缺失 / 误提交凭据这两个坑已替你处理掉。

---

## 0. 你需要先在本地准备好「三样东西」

签到脚本零第三方依赖，用刚装好的 Python 就能跑（`E:\Python\python.exe`，新开的终端里直接敲 `python` 也行）。

| 东西 | 怎么拿 | 在哪台机器 |
|---|---|---|
| 真实设备号 `deviceId` | `python 01_get_device_id.py` | 装过 Trae 客户端、登录过的那台 |
| 独立会话 `refreshToken`（+uid） | `python 02_login.py --device-id <上一步的号>` | 你本机即可，登录一次 |
| 账号数组 JSON | 登录成功后看生成的 `accounts.json` | — |

登录后打开 `accounts.json`，里面 `accounts` 数组那一段就是你要填进 Secret 的内容，形如：

```json
[
  {
    "name": "我的主号",
    "uid": "1000000000000001",
    "deviceId": "1234567890123456",
    "region": "CN",
    "accessToken": "",
    "refreshToken": "02_login.py 登录后自动写入的那串"
  }
]
```

> ⚠️ 三个硬性前提（README 已论证，这里只提醒）：
> 1. `deviceId` 必须是客户端真实注册的 Aha 号，编的会被拒成 9074。
> 2. **每个账号的 `deviceId` 必须各不相同**，一个号一天只能签一个账号（共用第二个起必 9095）。
> 3. 每条 `refreshToken` 来自该账号自己的 `02_login.py` 独立登录，别复制客户端 storage.json 里那份。
> 4. 每条账号**务必带上 `uid`** —— Actions 用 `uid` 作为 token 缓存的键，缺了 uid，token 轮换后缓存对不上，第二天就会失败。

---

## 1. 把仓库推到 GitHub

`accounts.json` / `.trae_token_cache.json` / `logs/` 已被 `.gitignore` 忽略，不会泄密。

```bash
cd "C:\Users\F\Desktop\Trae-Checkin-1.1"
git init
git add .
git commit -m "Trae checkin v1.1 + GitHub Actions"
# 在 GitHub 新建一个空仓库（建议 Public，Actions 完全免费），然后：
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

> 不想用命令行也行：在 GitHub 网页仓库里用「uploading an existing file」把除 `accounts.json` 外的文件传上去，注意保留 `.github/workflows/` 目录层级。

---

## 2. 添加 Secret

仓库 `Settings` → `Secrets and variables` → `Actions` → `New repository secret`：

| Name | Value | 必填 |
|---|---|---|
| `TRAE_ACCOUNTS` | 上面那段 `accounts` 数组 JSON（整段粘贴） | ✅ |
| `QYWX_TOKEN` | 企业微信机器人 key | 选填 |
| `PLUSPLUS_TOKEN` | PushPlus token | 选填 |
| `TRAE_WEBHOOK` | 自定义 webhook 地址 | 选填 |

推送项都留空就只打印日志、不推消息。

---

## 3. 启用并验证

1. `Actions` 标签页 → 左侧 `Trae 每日签到` → `Enable workflow`。
2. 点 `Run workflow`（输入框留空=跑全部，或填某账号 uid/序号只跑一个）→ 手动跑一次看日志。
3. 看 Actions 这次的 job 摘要 / artifact `trae-checkin-log-*` 里的 `logs/checkin_*.log`：
   - `✅ 签到成功` / `☑️ 已签到` → 成了。
   - `⏳ 待重试 9074` → 设备号大概率不对（不是真的“人多”）。
   - `⏳ 9095` → 这个设备今天已被别的账号签过，去给每个账号配各自真实的号。
   - `🔑 鉴权失败` → token 失效，回本地重新 `02_login.py` 一次，更新 Secret 里的 `refreshToken`。
4. 之后每天到点自动跑（默认北京 00:23）。

---

## 4. 时区：cron 写 UTC，不是北京时间

GitHub `schedule` 一律按 UTC，北京 = UTC+8，要**减 8 小时**：

| 想在北京时间 | cron 写 |
|---|---|
| 00:23 | `23 16 * * *`（仓库默认） |
| 03:23 | `23 19 * * *` |
| 12:00 | `0 4 * * *` |

改 `.github/workflows/checkin.yml` 里的 `cron:` 即可。

---

## 5. 这套方式的三个限制

1. **设备号还是得自己取**：Actions 跑在 GitHub 的机器上，没装 Trae，`01_get_device_id.py` 用不上，必须先在你本机取好填进 Secret。
2. **多账号 = 多个真实设备号**：一设备一天只能签一次，这个限制不会因为上 Actions 就消失。
3. **缓存丢了会失败**：`actions/cache` 连续 7 天没被访问会被清。如果工作流连着超过一周没成功跑过，取不回缓存就会退回 Secret 里那份旧 `refreshToken`（可能已作废），这时需要重新 `02_login.py` 一次并更新 Secret。

---

## 6. 一个容易忽略的互踢点

登录拿到的那串 `refreshToken` 是一条独立轮换链。**让 Actions 成为唯一的运行方**——不要在本地也长期跑 `03_checkin.py`，否则本地和 Actions 用的是同一条链（Secret 里那份 + 本地 accounts.json），谁先续期就把对方的作废，表现为「两边交替报鉴权失败」。本地验证签成一次后，后续交给 Actions 即可；真要临时本地跑，跑完记得把更新后的 token 同步回 Secret。
