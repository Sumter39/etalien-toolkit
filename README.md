<h1 align="center">ETALIEN-TOOLKIT</h1>

<p align="center">外星仔加速器（ETAlien Booster）的自动化工具</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6.svg" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB.svg" alt="Python: 3.8+">
</p>

两个部分互不依赖，可以只用其中一个：

- **模拟器端**：在 MuMu 模拟器里自动刷满当天「看广告领时长」的额度。
- **PC 端**：在退出客户端、关机、睡眠、长时间没操作时自动暂停计时。

## 目录

- [免责声明](#免责声明)
- [快速开始](#快速开始)
- [详细文档](#详细文档)
- [目录结构](#目录结构)
- [已知限制](#已知限制)
- [License](#license)

## 免责声明

- 仅供个人学习自用。自动化操作可能违反服务条款，用自己账号，后果自负。
- 不用于商业用途。
- 仓库里没有任何真实凭据。token 和设备 ID 要自己跑一遍抓取流程获得。

## 快速开始

### 前置

1. Windows 10 / 11 + Python 3.8+
2. MuMu 模拟器，安装与 OAID 配置见 [docs/模拟器安装指南.md](docs/模拟器安装指南.md)
3. 模拟器里装好外星仔并登录
4. PC 端装好外星仔客户端并登录

```bash
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
cp config.example.json config.json       # Git Bash
copy config.example.json config.json     # CMD
```

填 `config.json`：模拟器路径（`mumu_manager` / `adb_path` / `mumu_vmindex` / `serial`）、
`oaid`（任意 UUID）、`venv`（虚拟环境根目录，推荐 `.venv`）。必填项没填会报错指出缺哪项。
`config.json` 已被 `.gitignore` 忽略。

### 模拟器端

```bash
python src/scripts/adwatch.py --dry-run      # 只探测界面，确认能找到入口
python src/scripts/adwatch.py                # 正式跑，刷满今天额度
python src/scripts/adwatch.py --state        # 看今天跑到哪（不连模拟器）
python src/scripts/adwatch.py --install      # 装开机自启
python src/scripts/adwatch.py --no-update    # 遇到「发现新版本」只收掉、不安装
```

同一天重复触发是安全的：刷满了秒退，没刷满就接着补。

### PC 端

```bash
python src/tools/etapi.py scan          # 从客户端内存抓 token（自动提权）
python src/tools/etapi.py duration      # 查剩余时长
python src/scripts/guard.py             # 前台跑守护进程，Ctrl+C 停
python src/scripts/guard.py --status    # 看运行状态
python src/scripts/guard.py --install   # 装开机自启
```

`scan` 需要提权（客户端 manifest 是 `requireAdministrator`），UAC 关闭时静默完成。

### 跑测试

```bash
python -m unittest discover -s src/test -t src -v
```

`-t src` 不能省：用例内一律用 `from ..helpers import …`，需要把 `src` 作为顶层包。

## 详细文档

原理、实现细节与排查都写在 docs，README 不再重复：

- [方案与实施步骤.md](docs/方案与实施步骤.md) — 模拟器端：原理、额度、状态去重、排查速查
- [PC端时长守护.md](docs/PC端时长守护.md) — PC 端：接口逆向、守护进程、token 生命周期、暂停可靠性
- [模拟器安装指南.md](docs/模拟器安装指南.md) — MuMu 安装与 OAID 配置

## 目录结构

```
etalien-toolkit/
├── README.md
├── LICENSE                    # MIT
├── requirements.txt
├── config.example.json        # 配置模板，复制成 config.json 再填
├── .gitignore
├── docs/
│   ├── 方案与实施步骤.md
│   ├── PC端时长守护.md
│   └── 模拟器安装指南.md
├── src/
│   ├── etalien/
│   │   ├── api/               # 接口层：proto / creds / transport / endpoints
│   │   ├── adwatch/           # 模拟器端：emulator / adb / ui / progress / update / runner
│   │   └── timeguard/         # PC 端守护：window / poller / pauser / service / state
│   ├── scripts/               # 两个入口：adwatch.py / guard.py
│   ├── tools/                 # 手动工具：etapi.py / probe.py
│   └── test/                  # 离线单元测试
└── output/                    # 运行时生成，已被忽略（含凭据、设备 ID、日志）
```

## 已知限制

1. PC 端接口是从客户端内存里逆出来的，官方一改就失效，需要重新挖。
2. 模拟器端依赖「广告停留够时间就发奖」这条规律，发奖规则若变仍需重新实测。
3. 锁屏和关机场景的实机验证还不完整。
4. 多设备登录可能顶号；服务端状态是账号级的，本方案不涉及并发登录。
5. 自动化操作可能被风控，用自己账号，自行判断。

## License

[MIT](LICENSE)
