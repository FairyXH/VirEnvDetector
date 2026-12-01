<div align="center">
<h1>VirEnvDetector</h1>
<p>An environment-virtualization verifier from a plain app's perspective: reads standard Android APIs, compares controlled test data, and reports PASS / FAIL / NOT_ENABLED.</p>
<img src="https://img.shields.io/badge/type-test%20app-4B5563" alt="type"><img src="https://img.shields.io/badge/Android-10%2B-3DDC84" alt="Android"><img src="https://img.shields.io/badge/minSdk-26-blue" alt="minSdk"><img src="https://img.shields.io/badge/Kotlin%20%2B%20OkHttp-4.12.0-48B983" alt="Kotlin"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

VirEnvDetector is a **standalone Android app** (not an Xposed module). It reads system APIs as an ordinary third-party app would and verifies whether controlled test data takes effect. It targets Android development debugging, automated regression, and system compatibility validation.

It works in two layers:

1. **In-process reading** — calls `LocationManager`, `TelephonyManager`, `WifiManager`, BLE scanning, `SensorManager`, and other standard APIs, recording raw summaries.
2. **Expectation comparison** — pulls virtual expectations from the sibling module's ApiServer (`127.0.0.1:18790`, `X-ZVE-Token` auth) over a protected local interface and compares them item by item, producing `PASS` / `FAIL` / `SYNCING` / `NOT_ENABLED` / `UNKNOWN`.

> [!WARNING]
> This is a **test tool**, not a consumer feature app. It only sees virtualized data when used with the sibling virtualization module and added to that module's scope; on a device without the module, most checks show `UNKNOWN`.

## Features

| Capability | Notes |
|---|---|
| Multi-source reading | Location, route, GNSS, cellular, Wi-Fi, Bluetooth/BLE, sensors, subscriptions |
| Status model | `PASS` / `FAIL` / `SYNCING` / `NOT_ENABLED` / `UNKNOWN` |
| One-shot and continuous | Single check, continuous refresh, post-change sync wait, result clearing |
| Remote Collector (optional) | Uploads Bluetooth / WiFi / Cell / GPS / GNSS / Sensor / Environment / Other to a v1 server and validates ACK and sequence numbers |
| Report export | Saves recent results for scripts, CI, and regression |
| Module integration | Reads `/api/env/status`, `/api/location/status`, `/api/remote/status`, `/api/module/status`, `/api/recording/status` |
| Observe and record | Uses `/api/debug/observe/*` and `/api/recording/status` to inspect hook-layer results |
| Random simulation | Calls `/api/debug/random-env` to trigger randomized test data |

## Requirements

| Item | Value |
|---|---|
| `minSdk` | 26 |
| `targetSdk` | 36 |
| `compileSdk` | 36 |
| Build Tools | 36.1.0 |
| JVM Target | 21 |
| Dependency | `com.squareup.okhttp3:okhttp:4.12.0` |
| Version | `VERSION_CODE=49` → `1.4.9` |
| Runtime | Android 10+ (README baseline) |

**Permissions** (as declared in `AndroidManifest.xml`):

| Permission | Purpose |
|---|---|
| `INTERNET` / `ACCESS_NETWORK_STATE` | local API and optional remote collector |
| `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` | location and GNSS |
| `ACCESS_WIFI_STATE` / `CHANGE_WIFI_STATE` / `NEARBY_WIFI_DEVICES` | Wi-Fi scanning |
| `READ_PHONE_STATE` | cellular and subscriptions |
| `ACTIVITY_RECOGNITION` | sensors / step counting |
| `BLUETOOTH` / `BLUETOOTH_ADMIN` (≤ API 30) | legacy Bluetooth |
| `BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT` | API 31+ BLE scan and connect |

## Installation

<details>
<summary>Expand: install and first run</summary>

1. Build the debug APK or use an existing artifact.
2. Install:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n io.github.fairyxh.VirEnvDetector/.MainActivity
```

3. Grant the prompted runtime permissions on first launch.
4. To verify virtualized data: add this app to the sibling module's `scope.list` and restart it.
5. To use module automation endpoints: start the module ApiServer (default `127.0.0.1:18790`) and configure the token here.

</details>

## Quick Start

```powershell
.\gradlew.bat assembleDebug --console=plain --no-daemon > build.log 2>&1
Get-Content build.log -Tail 80

adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Usage

### Recommended test flow

1. Install and grant the permissions needed for this run.
2. Start the test controller (the sibling module) and create/import a repeatable profile.
3. Confirm listeners are registered and data is refreshing.
4. Start verification and record each item's status, raw summary, and timestamp.
5. Run regression cases for profile switches, device reconnects, process restarts, and permission changes.
6. Archive results with logs, profile version, and system version.
7. After testing, disable the test data and confirm the APIs return to defaults.

### Status semantics

| Status | Meaning |
|---|---|
| `PASS` | read data satisfies the current profile |
| `FAIL` | an enabled check disagrees with read data |
| `SYNCING` | profile just changed; waiting for the data link to sync |
| `NOT_ENABLED` | the check is disabled |
| `UNKNOWN` | data unreadable, empty, or unsupported by the system |

> `PASS` only means the Android API data plane matches the profile; it does **not** represent real hardware, RF links, or network-side state.

### Server test (optional)

The remote test uploads random Bluetooth / WiFi / Cell data, waits for a server ACK, then compares item existence against what the module actually returns. A server ACK `PASS` only proves RemoteEnvServer received and stored the data; a module-comparison `PASS` proves the module's returned data contains the matching entries. Neither overrides the other.

## How It Works

### Data flow (experimental diagram)

```mermaid
graph TD
    A[VirEnvDetector<br/>plain app process] -->|standard Android APIs| B[Location / Telephony / GNSS / WiFi / BLE / Sensor]
    A -->|HTTP 127.0.0.1:18790<br/>X-ZVE-Token| C[Sibling module ApiServer]
    C --> D[virtual expectations]
    C --> E[module hook state]
    A -->|optional WebSocket| F[RemoteEnvServer]
    G[module FrameworkEnvHookAdapter] -->|injects into this process| A
```

### Injection and scope

- This app is **not** an Xposed module: no libxposed dependency and no `META-INF/xposed` metadata.
- It relies on the sibling module's `FrameworkEnvHookAdapter`: only after `io.github.fairyxh.VirEnvDetector` is added to the module's `scope.list` does the module inject virtual location / cell / BLE / WiFi / sensor / GNSS data into this process.
- Sensor injection must take this path because a module cannot hook itself.

### Threading and lifecycle

- Network and scanning run on background threads; UI updates on the main thread.
- Data refreshes continuously while the page is open (`REFRESH_MS = 1000`).
- Listeners are unregistered and resources released in `Activity` destruction.
- After a profile change the app enters a bounded `SYNCING` window so transient mismatches are not reported as failures.

### Authentication

Calls to the module ApiServer carry an `X-ZVE-Token` header. The token is injected securely by the test environment and must never appear in public docs, issues, or logs.

## API Reference

This app is a **client** and exposes nothing. It consumes these sibling-module ApiServer endpoints:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/status`, `/api/env/status` | service and check status |
| GET | `/api/location/status`, `/api/route/status` | location / route status |
| GET | `/api/remote/status` | remote session and snapshot status |
| GET | `/api/module/status` | module status |
| GET | `/api/recording/status` | recording/replay status |
| GET | `/api/debug/observe/snapshot` | hook-layer observation snapshot |
| POST | `/api/debug/load-sample-profile` | load a sample profile |
| POST | `/api/debug/random-env` | trigger randomized test data |
| POST | `/api/debug/observe/start`, `/api/debug/observe/end` | start/end observation |
| POST | `/api/test/report` | submit or query results |
| GET | `/api/report/export` | export a report |

> Endpoints follow the sibling module's implementation; this repository does not contain that ApiServer source.

## Configuration

| Storage | Key | Notes |
|---|---|---|
| SharedPreferences `vir_env_detector` | `was_running` | auto-resume detection after process death |
| same | `remote_url` / `remote_token` / `remote_device` | remote collector config |
| same | `remote_result` / `remote_state` | last remote result and state |

> [!WARNING]
> `remote_token` is a credential. Remove it before exporting logs or filing issues.

## Project Structure

```text
VirEnvDetector/
├── app/src/main/
│   ├── AndroidManifest.xml
│   ├── java/io/github/fairyxh/VirEnvDetector/MainActivity.kt   # single Activity, ~2800 lines
│   ├── assets/                                                # test assets (no real credentials)
│   └── res/                                                   # icons and theme
├── docs/
│   ├── remote-simulated-data-format.md
│   └── remote-test-extension.md
├── buildSrc/src/main/kotlin/GitVersion.kt
├── gradle/ , gradlew , gradlew.bat
└── version.properties                                         # VERSION_CODE=49
```

## FAQ

**Q: Data is empty or stuck at `UNKNOWN`.**
Check runtime permissions, system capabilities, listener registration, and the last update time. Without module scope you read real system data, so virtual expectations cannot match.

**Q: Brief `SYNCING` after a profile switch.**
Expected. Re-run verification after the sync window closes.

**Q: Persistent `FAIL`.**
Verify profile version, enabled checks, system version, and process state, and keep logs. A `FAIL` may also mean the test profile did not take effect rather than an app defect.

**Q: Remote data does not update.**
Check the WebSocket connection, device online state, timestamps, sequence numbers, and server ACKs.

**Q: Report submission fails.**
Check that the module ApiServer is running, the `X-ZVE-Token` matches, and no proxy or wrong port is in use.

**Q: Behavior changed after an upgrade.**
Clear old test profiles, run the minimal sample profile and single-API read first, then expand the regression.

## Contributing

- New checks must define explicit `PASS` / `FAIL` / `UNKNOWN` conditions.
- Platform limitations must be reported as `UNKNOWN` or `NOT_ENABLED`, never as app defects.
- Run `assembleDebug` before submitting, and verify no token or device identifier was committed.

## License

GPL-3.0 (see `LICENSE`).

> This project is for software development, debugging, automated testing, and compatibility validation only. Ensure test devices, targets, and data handling stay within authorized bounds.
