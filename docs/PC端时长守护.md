# 外星仔加速器 · PC 端时长守护

> 目标：退出客户端、关机、睡眠、离开电脑时，时长自动停扣。
> 做法：常驻一个守护进程，在特定时刻替你调一次暂停接口。

---

## 一、计时规则

计时在服务端跑，与本地进程无关：

```
12:42:10  加速中，客户端在跑
          ↓ 60 秒  →  扣 62 秒
12:43:13  taskkill /F 强杀 etalien.exe
          ↓ 150 秒 →  扣 154 秒   ← 客户端已经退出，照扣
```

免费账号的时长需要手动暂停（官方 wiki：「退出加速器前请务必【手动暂停计时】」）；
自动暂停那套（`pcVipState` / `vip_time_pause` /「时长保护」）与 VIP 绑定。

---

## 二、接口是怎么挖出来的

token 明文躺在客户端进程内存里，直接读。

| 步骤 | 做法 | 收获 |
|---|---|---|
| 静态分析 | 翻 `data/app.so`（12 MB Dart AOT 快照） | 路由表、域名、协议类型 |
| 内存扫描 | 提权读 `etalien.exe` 内存，捞 HTTP/2 报文 | 鉴权头、设备 ID、完整请求格式 |

挖到的东西：

```
鉴权：authorization: <裸 token>          ← 直接是一段字符串
描述：x-eta: os=2&ver=1.24.11&dvc=<设备ID>&ch=default   ← 静态串
协议：HTTPS + protobuf，全部 POST
签名：sig 参数非强制，不带照样 200
```

接口清单：

| 接口 | 用途 |
|---|---|
| `/v2/account/remain/duration` | 读剩余时长 |
| `/v2/account/update/pause/state` | 上报暂停状态 |
| `/v2/account/pc/heartbeat` | 客户端心跳 |
| `ws://msg.et-api.com:8848/ws` | 常驻长连接（明文 WebSocket） |
| `https://system.et-api.com` | 另一套网关，带 `sig=&nonce=&ts=&ver=2023-08-28` HMAC 签名 |

### 响应报文的统一结构

所有接口（含错误）共用同一个 protobuf 骨架：

```
field1 = HTTP 状态码    field2 = 状态短语(Unauthorized)
field3 = 原因文本        field4 = 服务器时间戳
```

所以读 `field1` 和读 HTTP 状态码等价。

---

## 三、暂停接口的语义

请求体是 protobuf，就一个字段 `field1`。

`1` = 已暂停，`0` = 加速中。客户端上报的是状态，不是开关。

| 传值 | 结果 |
|---|---|
| `field1=1` | HTTP 200，已暂停 |
| `field1=0` | HTTP 200，加速中 |
| 重复传当前值 | HTTP 500 `can not update same pause state` |

返回 500 代表状态没变，可以直接用它探测当前状态。重复调用是无害的，
所以守护进程直接发就行，不必先查状态。

实测：

```
POST /v2/account/update/pause/state   field1=1  →  HTTP 200
暂停后采样 75 秒 → 时长 0 变化  ✅
（此时客户端进程已经杀掉，纯服务端状态）
```

---

## 四、覆盖的四个场景

`src/scripts/guard.py` 常驻后台，隐藏窗口，无界面。

| 场景 | 怎么感知 | 实测响应 |
|---|---|---|
| 关机 / 重启 / 注销 | `WM_QUERYENDSESSION` | 83 ms |
| 睡眠 / 休眠 / 合盖 | `WM_POWERBROADCAST` | 79 ms |
| 退出客户端 | 轮询进程表 | 95 ms |
| 锁屏 / 键鼠空闲超阈值 | `LogonUI.exe` + `GetLastInputInfo` | 84 ms |

关机只给 5 秒窗口，这里都在 100 毫秒以内，余量充足。

**不需要管理员权限**：暂停是纯服务端状态，本进程只发一个 HTTPS 请求，
不碰客户端进程，不触发 UIPI。

**要建一个隐藏的真窗口**：`WM_POWERBROADCAST` 只广播给顶层窗口，
message-only 窗口收不到。窗口保持隐藏，不进任务栏、不进 Alt+Tab。

---

## 五、两条保守的判定规则

1. **全屏应用豁免**：前台有铺满整屏的窗口时不判空闲（手柄打游戏不产生键鼠输入，只看
   空闲秒数不准）。最大化的普通窗口高度会矮一截（让出任务栏），不受影响。
2. **进程检测**：查询失败时按「客户端还在运行」处理。

---

## 六、安装与使用

```bash
cd <项目目录>
export PYTHONIOENCODING=utf-8

PY=python                              # 或你的虚拟环境解释器

$PY src/scripts/guard.py --install      # 装开机自启（写注册表 Run 键）
$PY src/scripts/guard.py                # 前台跑（Ctrl+C 停）
$PY src/scripts/guard.py --status       # 看状态 + 剩余时长
$PY src/scripts/guard.py --pause-now    # 手动暂停一次
$PY src/scripts/guard.py --stop         # 停掉守护
$PY src/scripts/guard.py --idle-min 30  # 改空闲阈值（默认 15 分钟）
$PY src/scripts/guard.py --uninstall    # 移除自启

$PY src/tools/etapi.py duration          # 查剩余时长（直接用 cred.json 里的 token 查）
```

### 凭据失效时怎么补

两条路，**先试第一条**（`guard` 自动补凭据时也是这个顺序）：

**① 提权重抓 PC 客户端的 token**（约 1 秒）：

```bash
$PY src/tools/etapi.py scan
```

一条命令搞定，提权自动完成。它会：

1. 发现自己不是管理员，自动提权重新拉起自己
2. 提权子进程读 `etalien.exe` 内存，用**大小写不敏感**的正则捞 `authorization:` 头
3. 结果写临时文件回传给父进程，由父进程落盘
4. 顺手校验一次接口，并对比新旧 token 是否变化

**② 第 ① 条走不通时**（客户端没开，或内存里没有现成的 token），
启模拟器借 App 的手续一份 —— App 带 `refresh/token` 逻辑，脚本跑完顺手把新 token
存进 `output/cred.json`：

```bash
$PY src/scripts/adwatch.py --renew-token
```

实测输出：

```
当前不是管理员，自动提权抓取…（若弹出 UAC 提示请点「是」）
扫描 281.3 MB / 0.4s（提权）
token : ************************…          ← 只回显前 40 位
dvc   : **********************             ← 设备 ID
ver   : 1.24.11
状态  : 与上次相同（token 没变）
校验  : HTTP 200 OK（剩余时长已取到）
```

前置条件是客户端在跑**且登录态还在**；没跑会直接提示。客户端的续期能力见第八节 ——
它换不出新 token，只能重新登录，所以这条路走不通时转到第 ② 步。

> 实现要点：客户端是 `requireAdministrator`，读它的内存要先提权
> （`ShellExecuteW(None,"runas",...)`）；子进程用 `pythonw.exe` 拉起，不闪黑框，
> 子进程没有 stdout，所以抓取逻辑一律写文件。

### 自启项

```
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run\EtalienTimeGuard
```

任务管理器 →「启动」标签里能看到、能禁用。零权限，不经过 shell。

### 凭据

`output/cred.json`（token + 来源端 os/ver）、`output/device.txt` 与 `config.json`
都在 `.gitignore` 里，仓库不含任何真实凭据，因机器而异的值一律从 `config.json` 现读。
守护进程启动时自检一次，之后每 30 分钟复检，状态变化才写日志。

---

## 七、实现要点

| 事项 | 做法 |
|---|---|
| 读客户端内存要提权 | 客户端是 `requireAdministrator`。`etapi.py scan` 自动提权重抓 |
| 提权子进程没有 stdout | 子进程用 `pythonw.exe` 拉起。抓取逻辑一律写文件，不 print |
| `ShellExecuteW runas` 的参数传递 | 直接把脚本路径和参数当成命令行串传进去：`"<脚本路径>" scan --elevated --result "<结果路径>"` |
| `field1` 的取值 | `1` 是暂停、`0` 是加速（它是状态，不是开关） |
| 重复上报返回 500 | 代表状态没变，幂等调用即可 |
| `WM_POWERBROADCAST` 的接收条件 | 必须是真顶层窗口，message-only 窗口收不到广播 |
| Flutter 界面抓控件 | `PrintWindow` 对 GPU 渲染无效，截图用 `ImageGrab` + 窗口置顶 |
| 自启位置 | 注册表 Run 键：`pythonw.exe` + 脚本路径，登录即触发 |
| 自启用基础解释器 | 装的是 `sys.base_prefix` 下的 `pythonw.exe`，不是 venv 里的转发脚本。venv 的转发器会为真解释器子进程建 kill-on-close 作业对象，关机时转发器先被结束、子进程跟着被杀，日志一个字节都写不出 |
| `x-eta` 的 `os` / `ver` 要与 token 来源端配对 | PC 端 `os=2`、App 端 `os=1`，配错一律回 `401 token expired`（不是权限问题）。`ver` 必须现读：App 端由 `android_ver()` 读 `dumpsys package`，PC 端由 `scan` 从内存抓，客户端升级后自动跟上 |
| `dvc` 与 token 来源端无关 | 用本机那一个（落 `output/device.txt`），服务端会校验它**属于当前账号**；占位值或拿 App 的 `android_id` 都回 `400 invalid device id` |
| 两份 token 权限是账号级的 | 不分端：App 那份调 PC 的读接口和暂停写接口都能过（写接口回 `500 can not update same`，不是 401）。`os`/`ver` 只是客户端标识，不用来卡鉴权 |
| 内存里的中文串 | Dart AOT 做了处理，从英文侧（类名、路径）找线索 |

---

## 八、token 的生命周期

**token 会过期，过期时刻由服务端掌握。**

### 证据链

| # | 观察 | 说明 |
|---|---|---|
| 1 | token 是 134 字符 base64url，解码后 100 字节密文 | 不是 JWT（无 `.` 分段），本地解析不出 `exp` |
| 2 | 篡改任意一位 → `401 cipher: message authentication failed` | 带 MAC 的自包含凭据（AES-GCM 一类），不是随机 session id |
| 3 | 格式错 → `401 invalid auth token` | 服务端先解密再校验，两类失败分得清 |
| 4 | app.so 里有 `get:tokenExpired` getter | 客户端确实有「过期」这个状态位 |
| 5 | 有 `/v2/account/refresh/token`，但要 `sig` 签名 | 缺签名回 `403 invalid sign, check the "sig" parameter`；算法在客户端里，脚本算不出来 |
| 6 | 提权读内存，全局搜 `expireTime` / `expiresDate` / `tokenExpired` | 命中的全是 Dart 类名字符串池、证书 Pin Rules、WebView Cookie，没有任何一处存着过期时间 |
| 7 | 内存里 token 明文只出现在请求头缓存里 | 全是 HTTP 请求头缓存，旁边没有时间字段。实测同一时刻 5 处：`authorization:` 2 处 + `Authorization:` 3 处 —— 大小写两种都有，所以搜它必须 `re.I` |
| 8 | 本地 Hive 库（`user_login_info.hive`）是 `HiveAesCipher` 加密 | 密钥运行时才取（`fetchEncryptKey`），本地读不出 |

第 4、6 条合起来说明：客户端手里只有「过期了没有」这个布尔值，没有「什么时候过期」——
撞上 401 才知道。

### 实测存活时长

```
10-01 01:24:35  App 那份签发
   │
   └─ 10-02 00:15  同账号另一次登录把本机顶掉 → 401  ← 这次是顶号导致，不是自然到期
```

| 凭据 | 存于 | 复检时刻 | 间隔 | 结果 |
|---|---|---|---|---|
| `pc-client` | 10-02 14:31 | 10-05 03:14 | 60 小时 | `401 token expired` |
| `android-app` | 10-05 00:33 | 10-05 15:20 | 15 小时 | `HTTP 200` |

寿命由服务端掌握、不固定。上表只说明「PC 那份至少能活 15 小时且 60 小时后已死」，
精确上限未知 —— 不要再拿单点间隔当寿命规律。

**「签发时间」也读不到**：内存里没有过期时间字段，本地库又是加密的，
所以只能靠「上一次探活通过是什么时候」来估算下限。

### 过期的表现

```
HTTP 401   field1=401  field2=Unauthorized
           field3=token expired      （或 invalid auth token / cipher: message authentication failed）
```

### 续期能力：两端不一样

| 端 | 续租逻辑 | 依据 |
|---|---|---|
| 安卓 App | **有。距上次续租满 24 小时、且冷启动时才调一次** | 反编译 `ETMyUserProfileManager.N()`：读 `LAST_REFRESH_TOKEN_TIME`，`interval >= 86400000` 才请求 `refresh/token`；唯一调用点是 `MainActivity.initData()` |
| PC 客户端 | **没有** | `app.so`（12 MB Dart AOT）的全量 `/v2/...` 路径表里**不含** `refresh/token`；实测杀进程冷启动后 token 一字未变 |

**「冷启动才触发」是实测结论**：App 的续租检查挂在 `MainActivity` 初始化上，一直开着
不关并不会续；只有冷启动一次、且距上次续租超 24 小时，才会去换。
PC 端连这个检查点都没有，**token 过期只能重新登录**。

PC 端冷启动实验（10-05 03:18）：

```
杀 etalien.exe（提权）→ 不重新登录、直接冷启动 → etapi.py scan
  token md5  5d036bf97ed74a1e  →  5d036bf97ed74a1e   没变
  再等 60 秒扫描                      5d036bf97ed74a1e   还是没变
```

对照组：10-05 03:13 那次 token 从 `zcziZiz-…` 变成 `9NpkFyt0…`，是**人工重新登录**换的。

> 拉起 `etalien.exe` 做实验的坑：它 manifest 是 `requireAdministrator`，
> `taskkill` 与 `subprocess.Popen` 都要提权（后者起的子进程还会被作业对象连坐杀掉）；
> WMI `Win32_Process.Create` 也起不动（`ReturnValue=8`）。
> **只有 COM `Schedule.Service` + `RunLevel=1` 有效** —— 任务由 `svchost` 建进程，
> 脱离一切作业对象。

### 于是补凭据这样做

脚本只做搬运，让**有续期能力的那一端**产出凭据：

1. **模拟器端**：每次跑 adwatch 都从 App 现读 token（App 自己会续），读一次就**复写**一次
   `output/cred.json`，**连来源端一起存**（`os=1` + 现读的 `ver`）—— 光有 token
   不知道该配哪组 x-eta，配错一律 401。`ver` 由 `android_ver()` 从
   `dumpsys package` 现读，**不写死**：写死的话 App 一升级就全线 401。
   **不看 token 变没变**：`saved` / `ts` 就是
   「谁最新」的依据，跳过写入会让这份的时间戳停在旧值，选凭据时就轮不到它。
2. **PC 端**：`guard` 读 `cred.json`，**按保存时间从新到旧探活**（`cred_rank()`）——
   谁最后被刷新过谁最可能还有效。哪份通过用哪份，选中的会被钉住，后续请求按它的 os/ver 拼 x-eta。
3. 撞上 401：模拟器端冷启动 App 逼它续期后再读一次（`read_progress(auto_renew=True)`）；
   PC 端只能**重新登录**客户端，再用 `etapi.py scan` 抓一份新的。都不行就打醒目日志。

### 守护进程的自愈策略

- **探活节奏**：启动时 + 每 30 分钟复检一次凭据（`resolve_cred()`），状态变化才写日志
  （可用→不可用打 `⚠ 凭据不可用：…`，恢复时打 `✓ 凭据可用：…`）。复检被节流跳过时
  沿用上次结论，所以 `--status` 看到的始终是最近一次真实探活的结果。
- **补凭据**：自检发现两份都废 → 第一次轮询就立刻补，不干等 30 分钟。顺序是先 PC 后 App：
  **① `etapi.py scan`**（提权读 PC 客户端内存，约 1 秒、**不启模拟器**）—— 客户端没在运行时
  直接跳过这一步；扫不到就隔 5 秒重扫，共 3 次（token 明文只在请求头缓冲区里存活，
  隔一会儿才有机会扫到）。走不通才 **② `adwatch.py --renew-token`**（启模拟器借 App 的手，
  约 1 分钟）。
- **失效判定**：只有 401 才算凭据失效。`check_cred()` 返回三态：`True` 可用 / `False`
  明确失效 / `None` 判断不了（没网、超时、5xx）。判断不了时既不报警也不去续期。
- **就地重试**：`pause()` 撞上 401 会就地换凭据重试，不等周期复检 —— 暂停是关机 / 休眠
  这类关键时刻才触发的，等不起。**关机 / 注销 / 睡眠走 `fast` 路径**：只发一次请求，
  401 也不换凭据，超时收紧到 `fast_timeout`（2 秒），把请求压在 Windows 判「未响应」的
  5 秒阈值以内。
- **状态可见**：两份凭据全过期时打醒目日志，并以 `token-expired` 落进状态文件（`--status`
  可见）；「末次结果」把 `no-token`（没有凭据文件）和 `net-error`（网络 / 连接失败）
  分开显示。

手动恢复两条路：跑一次 `src/tools/etapi.py scan`（客户端在运行、登录态还在时），或跑一次 adwatch
（它会把 App 端的新 token 存下来）。PC 端那份过期后 `scan` 也抓不到 —— 必须先在客户端里重新登录。

---

## 九、暂停的可靠性与闸门

### 并发闸门

消息循环（关机 / 睡眠）和轮询线程（客户端退出 / 锁屏 / 空闲）都可能在同一刻喊暂停。
靠 `pauser._claim_pause()` 抢闸门：只有一条真正发请求，其余让位（返回 `None`）。
不加锁就会各发一次，服务端虽然幂等，但白占关机窗口里宝贵的时间。

**免重发窗口带失效时间**（`DONE_OK_TTL = 3.0` 秒）：发成功后 3 秒内后续触发直接让位，
用来吸收 `WM_QUERYENDSESSION` 和紧随其后的 `WM_ENDSESSION` 这对重复通知。
过期自动失效。

> 这个 TTL 是修 bug 加的。原实现是个**没有时效的布尔位** `done_ok`：
> 一旦置 True 就活到进程重启，把之后**每一次**暂停（锁屏、空闲、下一次关机）全部短路掉，
> 而且是**静默**短路 —— `pause()` 直接 `return None`，一个字节的日志都不写。
> 2026-10-03 01:47、10-04 14:53、10-05 02:08 三次关机暂停就是这么漏掉的
> （日志里只有「收到系统结束会话通知」，后面什么都没有；距上一次成功分别隔了 30、21、
> 96 分钟，早超出任何合理的去重窗口）。
>
> 另有 5 次关机通知（10-06 02:43、10-07 03:57、10-10 20:57、10-11 20:39、10-13 02:09）
> 同样没写结果行，但那是**应当的**：距前一次成功暂停只有 0~2 秒，服务端已经是暂停态，
> 再发一次纯属占关机窗口。别把它们和上面三次算一类。

### 「飞行中」不去重（已知取舍）

删掉 `_INFLIGHT["ch"]` 占位牌之后，**同一刻正在飞行的请求之间不再互斥** ——
闸门只在「刚发成功过」时让位，对「别人正在发」没有占位。

实际影响很小：目前只有轮询线程和消息线程两条触发路径，各自串行，只有两者恰好重叠
（轮询发请求的 ~100ms 内又收到关机通知）才会多发一次。概率约 0.0006% 量级，
后果只是服务端多收一次幂等请求（回 `500 same pause state`），不会扣错时长。

保留占位要引入第二个 TTL 和第二条释放路径，用一个复杂度换一个几乎不发生的场景，不值。

### DNS 必须提前解析

`getaddrinfo()` 是阻塞的系统调用、**没有取消接口**（POSIX / Windows 都没提供），
而关机时 Windows 会先拆网络组件再通知程序，那一刻的解析可能长时间不返回 ——
实测把解析卡住 8 秒，一个设了 2 秒超时的请求真跑了 8.17 秒。
系统判「未响应」只有 5 秒，拖过去会弹「此应用阻止关机」。

做法是**提前把地址解析好缓存起来**（`transport.prewarm()`），并让缓存在请求路径上真正生效 ——
urllib 不会来查我们的缓存，所以把 `socket.getaddrinfo` 换成「缓存优先」的版本（装一次，
缓存没命中时照旧走真实解析）：

```
prewarm()             解析一次 → _DNS_CACHE[host] = (解析参数, 结果)
     ↓
_install_cache()      socket.getaddrinfo 换成缓存优先版本
     ↓
urllib → socket.create_connection → getaddrinfo
                      主机 + 端口 + 协议族全对得上 → 直接返回，不碰系统调用
```

> 这里踩过一次坑：最初只把解析结果存进 `_DNS_CACHE`，以为 `call()` 会去读它，
> 实际请求路径上零引用 —— 缓存形同虚设，关机时照旧现场解析。
> 2026-10-14 02:46 因此被 `winsrvext` 记成「延迟关机 5032 毫秒」后强杀，
> 两条暂停请求一行日志都没写出来。修复就是上表的替换做法。

开机自启时网络往往还没就绪，`prewarm()` 第一次**必然失败**，此时会打一条警告日志，
由轮询线程定期重试（`dns_ready()` 为假就补一次 `prewarm()`）。连接层失败时会
`forget_dns()` 丢掉缓存，免得 CDN 换过地址后一直拿着旧 IP 连不上。

> 曾经用过「子线程 + `join(timeout)`」模拟 DNS 超时，但 `getaddrinfo` 不可取消 ——
> 超时只能让主线程不再等待，工作线程仍在系统调用里挂着，属于**线程泄漏**。
> 且那个机制的唯一退路（「落盘欠账 + 开机补发」）后来被删了，快速失败之后没人来补，
> 于是改成「预热 + 补预热」：让失败压根别发生，比失败后补救更实在。

---

## 十、其它风险

- `resolution_mode` 保持 `phone.1`（模拟器那边的事，与本文无关，一并提醒）。
- 多设备登录可能顶号。服务端状态是账号级的，本方案不涉及并发登录，风险低。
- 接口随时可能改，改了就重新挖一次，方法在第二节。
