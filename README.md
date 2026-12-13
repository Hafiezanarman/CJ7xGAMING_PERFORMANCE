# CJ7xGAMING PERFORMANCE

**Hardware-aware Android performance module for gaming. Reversible, thermal-safe, and built on real interfaces only.**

- **Author:** CJ7xGAMING
- **Version:** 1.0.3
- **Platform:** Android 12–17, ARM64
- **Root managers:** Magisk, KernelSU, KernelSU-Next, APatch
- **License:** MIT

CJ7xGAMING PERFORMANCE is not a pile of `setprop` placeholders. It probes the actual kernel, CPU, GPU, memory, ZRAM, storage, and scheduler interfaces on your device, then changes only the values that are present, writable, and explicitly allow-listed. Every kernel write is backed up first, verified after writing, and restored by **Restore**, **Disable**, or **Uninstall**.

> **Safety model:** no frequency forcing, no voltage changes, no thermal disabling, no boot-partition writes, no vendor-config overwrites.

---

## What it actually does

| Engine | Real changes | Guardrails |
|---|---|---|
| **CPU** | Generic Linux scheduler tunables (`sched_latency_ns`, `sched_min_granularity_ns`, `sched_wakeup_granularity_ns`, `sched_nr_migrate`) and schedutil rate limits where present. A modest top-app UClamp floor during game sessions. | Never writes `scaling_governor`, `scaling_min_freq`, `scaling_max_freq`, voltages, or thermal limits. Vendor CPU frequency scaling is preserved. |
| **GPU** | Adreno `idle_timer`; `adreno_tz/powersave` only during a game session. | No forced GPU clocks, bus/rail votes, or voltage. Mali and PowerVR are detected for reporting but left at vendor settings. |
| **RAM / ZRAM** | Raises `swappiness` only when ZRAM exists; lowers an unusually aggressive `vfs_cache_pressure` toward 100. | No harmful `swappiness=10`, no `extra_free_kbytes=0`, no LMKD property overwrites. |
| **I/O** | Scheduler selection (only from the kernel’s available list), safe read-ahead increase, optional I/O stats disable. | Only the detected internal block device is touched. SD cards and USB storage are left alone. |
| **UI** | Android global animation scales via the supported `settings` command. | No fake `debug.egl.*`, `view.draw_optimize`, or touch `res` properties. |
| **Gaming** | Foreground package detection, configured profiles, automatic Unity runtime detection, reversible CPU/GPU game transaction, process `nice` value. | No fake game mode, no forced frequencies, no persistent changes after the game leaves the foreground. |
| **Safety** | Manifest backups, atomic config updates, read-back verification, per-write rollback, thermal guard, boot-loop guard, run lock. | A failed write restores the previous value immediately. Repeated boot failures disable the module. |

---

## Requirements

- ARM64 Android device (Android 12 / SDK 31 or newer recommended).
- Magisk 20.4+, KernelSU, KernelSU-Next, or APatch.
- Root access for the CLI and WebUI controls.
- The module bundles BusyBox for Android NDK 1.36.1 (ARM64) at `/system/bin/busybox` for consistent archive inspection. Other engines continue to use Android's standard shell and tools; no system applet symlinks are installed. GPL-2.0 attribution and source links are included in `licenses/`.

---

## Installation

1. Download `CJ7xGAMING_PERFORMANCE-v1.0.3.zip` from the `dist/` output or a release.
2. Flash it in Magisk, KernelSU, KernelSU-Next, or APatch (manager support varies by release).
3. Reboot.
4. Open the WebUI from your root manager, or run:

```sh
su -c 'sh /data/adb/modules/cj7xgaming_performance/action.sh status'
```

The installer creates the persistent runtime directory:

```
/data/adb/cj7xgaming_performance/
├── backup/        # kernel/sysfs originals + Android settings originals
├── config/        # your runtime settings, game profiles, detected device data
├── logs/          # module.log
├── state/         # runtime state and thermal/game snapshots
└── txn/           # per-operation transaction snapshots
```

Module updates do **not** overwrite your runtime settings or backups.

See [docs/INSTALL.md](docs/INSTALL.md) for manager-specific notes and recovery steps.

---

## CLI

```sh
sh /data/adb/modules/cj7xgaming_performance/action.sh <command>
```

| Command | Purpose |
|---|---|
| `status` | Module, device, engine, gaming, thermal, and backup status. |
| `optimize [balanced\|gaming]` | Apply the selected profile now. |
| `restore` | Restore every backed-up kernel and Android setting value. |
| `detect` | Run full hardware detection and refresh `device.conf`. |
| `logs [lines]` | Show recent module log lines (default 60, max 500). |
| `json [--write]` | Print the status JSON, or write `webroot/status.json`. |
| `set <key> <value>` | Change a validated setting. |
| `get <key>` | Read a setting. |
| `profile [balanced\|gaming]` | Show or set the boot CPU profile. |
| `game list` | List configured game profiles. |
| `daemon [status|start|stop|restart]` | View or control the background service. |
| `game add <pkg> <profile> [label]` | Add or update a game profile. |
| `game remove <pkg>` | Remove a game profile. |
| `game tick` | Run one foreground-game check immediately. |
| `disable` | Restore values and disable the module. |
| `enable` | Re-enable the module (reboot or optimize to apply). |
| `version` | Print version information. |
| `help` | Show command help. |

Output uses `[OK]`, `[WARN]`, `[FAIL]`, and `[..]` markers. All decisions and writes are also written to `module.log`.

Examples:

```sh
su -c 'sh /data/adb/modules/cj7xgaming_performance/action.sh optimize gaming'
su -c 'sh /data/adb/modules/cj7xgaming_performance/action.sh set UI_ANIMATION_SCALE 0.5'
su -c 'sh /data/adb/modules/cj7xgaming_performance/action.sh game add com.example.game balanced "Example Game"'
```

Full reference: [docs/USAGE.md](docs/USAGE.md).

---

## WebUI

The module ships a self-contained AMOLED WebUI in `webroot/`:

- Pure black background with purple / electric-blue Liquid Glass styling.
- Dashboard with real engine matrix, device stats, thermal state, and recent activity.
- Local CJ7xGAMING banner artwork with responsive AMOLED styling.
- CPU clusters and scheduler information.
- GPU vendor, frequencies, and reversible notes.
- RAM / ZRAM rings and memory telemetry.
- Storage queue and scheduler information.
- Gaming profiles, foreground session, add/remove controls, quick-add for Mobile Legends.
- Device and module information.
- Live `module.log` viewer with copy and auto-refresh.
- Safety center with restore, disable, and enable actions.
- Validated settings editor.

The WebUI uses the KernelSU / APatch bridge:

```js
ksu.exec(command, JSON.stringify(options), callbackName)
```

If the bridge is unavailable, it falls back to the generated `webroot/status.json` snapshot and clearly shows that live controls are unavailable. It never fabricates telemetry.

The Safety screen includes live daemon status and Start / Stop controls. The
systemless overlay installs `cjxgaming-daemon` in `/system/bin` to forward
commands to the installed module. Stopping is graceful and rolls back active
game tuning before the service exits.

The overlay also installs `cjxgaming-tweak` in `/system/bin` as a shortcut for
the module's reversible, hardware-aware optimizer. Run `cjxgaming-tweak` to
use the configured CPU profile, or pass `balanced` or `gaming` explicitly.
BusyBox NDK 1.36.1 is available at `/system/bin/busybox`; for example,
`busybox unzip -l file.zip`. The module uses this copy to inspect Unity APKs
when deciding whether to activate automatic game tuning.

## Root-manager update notifications

`module.prop` points to this repository's raw `update.json`. The manifest
advertises `v1.0.3` (`versionCode` 10003) and downloads the ZIP from the matching
GitHub Release. Install this version once; older installs without `updateJson`
cannot poll for updates.

To publish a release, push the source to the `main` branch and push a matching
version tag such as `v1.0.3`. The GitHub Actions workflow builds the ZIP and
attaches it to the release. Keep the manifest version, code, and asset URL
aligned with `module.prop` and the release asset for every later version.

---

## Gaming support

Default profiles:

| Package | Profile | Label |
|---|---|---|
| `com.mobile.legends` | performance | Mobile Legends: Bang Bang |
| `com.mobilelegends.mi` | performance | Mobile Legends (MI) |

The foreground package is detected from Android’s activity manager. When a configured game comes to the foreground, the module:

1. snapshots the current CPU/GPU values in a game transaction,
2. applies the gaming CPU profile and safe Adreno controls,
3. applies a modest top-app UClamp floor,
4. lowers the game process nice value (default `-5`).

When the game leaves the foreground, or the configured thermal limit is reached, the transaction is rolled back to the pre-game values.

Unity apps are detected by checking installed APK archives for `libunity.so` or
`libil2cpp.so`; results are cached until the app's APK paths change. This
automatic detection is enabled by default and uses `DEFAULT_GAME_PROFILE`.
Explicit entries in `gaming.conf` take priority. Set `UNITY_AUTO_DETECT=0` to
turn it off. Some non-game Unity apps may also match because Android does not
expose a universal game category for every package.

Add a game:

```sh
su -c 'sh /data/adb/modules/cj7xgaming_performance/action.sh game add com.your.game performance "Your Game"'
```

---

## Configuration

Runtime settings live in:

```
/data/adb/cj7xgaming_performance/config/settings.conf
```

Use `action.sh set` or the WebUI to change them. Validated keys include:

`APPLY_ON_BOOT`, `ENABLE_CPU`, `ENABLE_GPU`, `ENABLE_RAM`, `ENABLE_IO`, `ENABLE_GAMING`, `ENABLE_UI`, `CPU_PROFILE`, `GPU_BALANCED_IDLE_TIMER_MS`, `GPU_GAMING_IDLE_TIMER_MS`, `IO_SCHEDULER`, `IO_READ_AHEAD_KB`, `IO_DISABLE_STATS`, `RAM_ZRAM_TUNING`, `RAM_SWAPPINESS`, `UI_ANIMATION_SCALE`, `DEFAULT_GAME_PROFILE`, `UNITY_AUTO_DETECT`, `GAME_POLL_INTERVAL`, `GAME_RENICE`, `LOG_LEVEL`, `BOOT_GUARD_LIMIT`, `THERMAL_GUARD`, `THERMAL_LIMIT_C`.

Every value is range-checked. Unknown keys and invalid values are rejected.

---

## Safety and recovery

- **Backups:** originals are stored in `backup/` with a manifest.
- **Verification:** every kernel write is read back; a mismatch triggers an immediate restore of that node.
- **Transactions:** game boosts are rolled back to the boot values, not to random defaults.
- **Thermal guard:** CPU/GPU boosts are skipped or rolled back when the hottest readable thermal zone reaches `THERMAL_LIMIT_C`.
- **Boot-loop guard:** unfinished boots are counted in `state/boot_attempts`; after the configured limit the module writes `disable` and stops.
- **Uninstall:** restores originals before removing runtime state.

If a device is stuck before the guard can act, disable the module from your root manager or remove the module directory in recovery. Details: [docs/SAFETY.md](docs/SAFETY.md).

---

## Build and test

```sh
sh build.sh
```

The build script:

1. validates every shell script with `sh -n`,
2. checks the WebUI JavaScript with `node --check` when Node is available,
3. validates `module.prop`,
4. creates `dist/CJ7xGAMING_PERFORMANCE-v1.0.3.zip`.

`sh build.sh` checks the syntax of every shell script, checks the WebUI JavaScript when Node.js is installed, and validates the generated ZIP. Device-level tuning behavior still needs to be reviewed on the target kernel; this source environment cannot establish performance gains or root-manager compatibility on every device.

---

## Repository layout

```
.
├── action.sh                 # CLI / Magisk action button
├── build.sh                  # reproducible ZIP builder
├── customize.sh              # installer customization
├── common/                   # logger, detection, safety, engines, report
├── config/                   # default settings, gaming profiles, device template
├── docs/                     # install, usage, safety, testing
├── META-INF/                 # Magisk installer entry
├── module.prop
├── post-fs-data.sh
├── service.sh
├── system/bin/              # systemless daemon and optimization commands
├── uninstall.sh
└── webroot/                  # AMOLED WebUI (index.html, style.css, app.js)
```

---

## License

MIT. See [LICENSE](LICENSE).

**Disclaimer:** Use at your own risk. The module is designed to be conservative and reversible, but every device and kernel is different. Keep a recent backup and know how to disable a root module before flashing.
