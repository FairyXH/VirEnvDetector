<div align="center">
<h1>VirEnvDetector</h1>
<p>普通应用视角的环境虚拟化验证器：读取标准 Android API，比对受控测试数据，产出 PASS / FAIL / NOT_ENABLED 报告。</p>
<img src="https://img.shields.io/badge/type-test%20app-4B5563" alt="type"><img src="https://img.shields.io/badge/Android-10%2B-3DDC84" alt="Android"><img src="https://img.shields.io/badge/minSdk-26-blue" alt="minSdk"><img src="https://img.shields.io/badge/Kotlin%20%2B%20OkHttp-4.12.0-48B983" alt="Kotlin"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [工作原理](#工作原理)
- [API 参考](#api-参考)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

VirEnvDetector 是一个**独立 Android 应用**（不是 Xposed 模块），以「普通第三方应用」的视角读取系统 API，验证受控测试数据是否按预期生效。它面向 Android 开发调试、自动化回归与系统兼容性验证。

它的工作方式有两层：

1. **本进程实读** —— 直接调用 `LocationManager`、`TelephonyManager`、`WifiManager`、BLE 扫描、`SensorManager` 等标准 API，记录原始数据摘要。
2. **期望值比对** —— 通过本地受保护接口向同族模块的 ApiServer 拉取虚拟期望配置（`127.0.0.1:18790`，`X-ZVE-Token` 鉴权），与实读结果逐项比较，生成 `PASS` / `FAIL` / `SYNCING` / `NOT_ENABLED` / `UNKNOWN`。

> [!WARNING]
> 本应用是**测试工具**，不是面向终端用户的功能应用。它必须与同族的虚拟环境模块配合，并加入模块作用域后才会读到虚拟化数据；对未配置模块的设备，多数测试项会显示 `UNKNOWN`。

## 特性

| 能力 | 说明 |
|---|---|
| 多源持续读取 | 位置、轨迹、GNSS、蜂窝、Wi-Fi、Bluetooth/BLE、传感器、订阅信息 |
| 状态判定 | `PASS` / `FAIL` / `SYNCING` / `NOT_ENABLED` / `UNKNOWN` 五态 |
| 单次与持续校验 | 单次校验、持续刷新、配置切换后的同步等待、结果清理 |
| 远程 Collector（可选） | 按服务端 v1 标准上传 Bluetooth / WiFi / Cell / GPS / GNSS / Sensor / Environment / Other 八类数据，校验 ACK 与序列号 |
| 报告导出 | 保存最近测试结果，供脚本 / CI / 回归使用 |
| 模块联动 | 拉取 `/api/env/status`、`/api/location/status`、`/api/remote/status`、`/api/module/status`、`/api/recording/status` 等状态 |
| 观测与录制 | 调用模块的 `/api/debug/observe/*` 与 `/api/recording/status` 观察 Hook 层结果 |
| 随机模拟 | 调用 `/api/debug/random-env` 触发随机测试数据 |

## 环境要求

| 项 | 值 |
|---|---|
| `minSdk` | 26 |
| `targetSdk` | 36 |
| `compileSdk` | 36 |
| Build Tools | 36.1.0 |
| JVM Target | 21 |
| 依赖 | `com.squareup.okhttp3:okhttp:4.12.0` |
| 版本 | `VERSION_CODE=49` → `1.4.9` |
| 运行系统 | Android 10 及以上（README 基线） |

**权限**（`AndroidManifest.xml` 实际声明）：

| 权限 | 用途 |
|---|---|
| `INTERNET` / `ACCESS_NETWORK_STATE` | 本地 API 与可选远程 Collector |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | 位置与 GNSS |
| `ACCESS_WIFI_STATE` / `CHANGE_WIFI_STATE` / `NEARBY_WIFI_DEVICES` | Wi-Fi 扫描 |
| `READ_PHONE_STATE` | 蜂窝与订阅 |
| `ACTIVITY_RECOGNITION` | 传感器/步频 |
| `BLUETOOTH` / `BLUETOOTH_ADMIN`（≤ API 30） | 旧版蓝牙 |
| `BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT` | API 31+ 蓝牙扫描与连接 |

## 安装

<details>
<summary>展开：安装与首次运行</summary>

1. 构建 Debug APK 或使用已有产物。
2. 安装：

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n io.github.fairyxh.VirEnvDetector/.MainActivity
```

3. 首次启动按系统提示授予权限。
4. 若需要验证虚拟化数据：把本应用加入同族模块的 `scope.list`，重启应用。
5. 若需要模块自动化接口：先启动模块的 ApiServer（默认 `127.0.0.1:18790`），再在检测器中配置 Token。

</details>

## 快速开始

```powershell
.\gradlew.bat assembleDebug --console=plain --no-daemon > build.log 2>&1
Get-Content build.log -Tail 80

adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 使用说明

### 推荐测试流程

1. 安装 APK，授予本次测试所需权限；
2. 启动测试控制端（同族模块），创建或导入可重复的测试配置；
3. 在检测器中确认监听器已注册并等待数据刷新；
4. 点击开始校验，记录各测试项状态、实读摘要和更新时间；
5. 对配置切换、设备重连、进程重启、权限变化分别做回归；
6. 将结果与日志、配置版本、系统版本一起归档；
7. 测试完成后关闭测试数据，确认 API 恢复默认状态。

### 状态语义

| 状态 | 含义 |
|---|---|
| `PASS` | 实读数据满足当前测试配置的校验条件 |
| `FAIL` | 已启用测试项与实读结果不一致 |
| `SYNCING` | 配置刚变更，正在等待数据链路同步 |
| `NOT_ENABLED` | 当前测试项未启用 |
| `UNKNOWN` | 数据不可读、为空或系统未提供该能力 |

> `PASS` 只说明 Android API 数据面符合配置，**不代表**真实硬件、射频链路或网络侧状态。

### 服务端测试（可选）

远程测试上传随机 Bluetooth / WiFi / Cell 数据，等待服务端 ACK，再与模块实际返回值做条目存在性比对。服务端 ACK 的 `PASS` 只证明 RemoteEnvServer 接收并保存了数据；模块对比的 `PASS` 才说明模块返回中包含对应条目。两者不互相覆盖。

## 工作原理

### 数据流（实验性示意图）

```mermaid
graph TD
    A[VirEnvDetector<br/>普通应用进程] -->|标准 Android API| B[Location / Telephony / GNSS / WiFi / BLE / Sensor]
    A -->|HTTP 127.0.0.1:18790<br/>X-ZVE-Token| C[同族模块 ApiServer]
    C --> D[虚拟期望配置]
    C --> E[模块 Hook 状态]
    A -->|WebSocket 可选| F[RemoteEnvServer]
    G[模块 FrameworkEnvHookAdapter] -->|注入本进程| A
```

### 注入与作用域

- 本应用**自身不是 Xposed 模块**，不包含 libxposed 依赖与 `META-INF/xposed` 元数据。
- 它依赖同族模块的 `FrameworkEnvHookAdapter`：只有把 `io.github.fairyxh.VirEnvDetector` 加入模块 `scope.list`，模块才会向本进程注入虚拟位置 / 基站 / BLE / WiFi / 传感器 / GNSS 数据。
- 传感器注入必须走这条路径，因为模块无法 Hook 自己。

### 线程与生命周期

- 网络与扫描在后台线程执行，界面在主线程更新；
- 页面打开期间持续刷新（`REFRESH_MS = 1000`）；
- `Activity` 销毁时注销监听器并释放资源；
- 配置变更后进入有限时长的 `SYNCING`，避免把瞬时不一致判为失败。

### 鉴权

调用模块 ApiServer 时使用 `X-ZVE-Token` 请求头；Token 由测试环境安全注入，不应写入公开文档、Issue 或日志。

## API 参考

本应用是**客户端**，不对外提供服务。它消费同族模块 ApiServer 的以下端点：

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/api/status`、`/api/env/status` | 服务与测试项状态 |
| GET | `/api/location/status`、`/api/route/status` | 位置 / 轨迹状态 |
| GET | `/api/remote/status` | 远程会话与数据快照 |
| GET | `/api/module/status` | 模块状态 |
| GET | `/api/recording/status` | 录制/回放状态 |
| GET | `/api/debug/observe/snapshot` | Hook 层观测快照 |
| POST | `/api/debug/load-sample-profile` | 加载示例测试配置 |
| POST | `/api/debug/random-env` | 触发随机测试数据 |
| POST | `/api/debug/observe/start`、`/api/debug/observe/end` | 开始/结束观测 |
| POST | `/api/test/report` | 提交或查询测试结果 |
| GET | `/api/report/export` | 导出报告 |

> 端点以同族模块的实现为准。本仓库不包含该 ApiServer 的源码。

## 配置

| 存储 | 键 | 说明 |
|---|---|---|
| SharedPreferences `vir_env_detector` | `was_running` | 进程被杀后重开是否自动恢复检测 |
| 同上 | `remote_url` / `remote_token` / `remote_device` | 远程 Collector 配置 |
| 同上 | `remote_result` / `remote_state` | 最近远程测试结果与状态 |

> [!WARNING]
> `remote_token` 属于凭据。导出日志或提交 Issue 前请先移除。

## 项目结构

```text
VirEnvDetector/
├── app/src/main/
│   ├── AndroidManifest.xml
│   ├── java/io/github/fairyxh/VirEnvDetector/MainActivity.kt   # 单 Activity，约 2800 行
│   ├── assets/                                                # 测试环境资源（勿提交真实凭据）
│   └── res/                                                   # 图标与主题
├── docs/
│   ├── remote-simulated-data-format.md
│   └── remote-test-extension.md
├── buildSrc/src/main/kotlin/GitVersion.kt
├── gradle/ , gradlew , gradlew.bat
└── version.properties                                         # VERSION_CODE=49
```

## 常见问题

**Q：数据为空或一直 `UNKNOWN`。**
检查运行时权限、系统能力、监听器注册状态与最近更新时间。未加入同族模块作用域时，读到的是真实系统数据，虚拟配置自然对不上。

**Q：配置切换后短暂 `SYNCING`。**
正常。等同步窗口结束后重新校验一次。

**Q：持续 `FAIL`。**
核对配置版本、测试项开关、系统版本与测试进程状态，并保存日志。注意 `FAIL` 也可能是测试配置未生效，而非应用缺陷。

**Q：远程数据不更新。**
检查 WebSocket 连接、设备在线状态、数据时间戳、序列号与服务端 ACK。

**Q：报告提交失败。**
检查模块 ApiServer 是否运行、`X-ZVE-Token` 是否一致、是否误用代理或错误端口。

**Q：升级后行为变化。**
清理旧测试配置，先跑最小示例配置与单项 API 读取，再扩大回归范围。

## 贡献

- 新增测试项必须定义明确的 `PASS` / `FAIL` / `UNKNOWN` 判定条件；
- 平台限制导致的不可读应标记为 `UNKNOWN` 或 `NOT_ENABLED`，不能误报为应用缺陷；
- 提交前运行 `assembleDebug`，并确认未把 Token、设备标识写入仓库。

## 许可证

GPL-3.0（见 `LICENSE`）。

> 本项目仅用于软件开发、调试、自动化测试与兼容性验证。请确保测试设备、测试对象与数据处理均在合法授权范围内。
