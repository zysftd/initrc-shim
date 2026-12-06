## 一加 8T (kebab) — crDroid 13.x 内核，2026-12-06 (v1.3.0)

基于 crDroid 官方 `17.0` 内核树，适配 **crDroid 17.0-20261126**。

在 v1.2.0 基础上**恢复了 SUS_PATH（路径隐藏）**，这是隐藏功能里最关键的一项。

## 相比 v1.2.0 的变化

v1.2.0 为了修好图片加载，一次性关掉了 SUSFS 的四个功能。本版把 `SUS_PATH` 单独加回来并验证通过，说明**当初的元凶只是另外三项**。

| SUSFS 功能 | v1.2.0 | v1.3.0 |
|---|---|---|
| `SUS_PATH`（隐藏路径） | ❌ 关 | ✅ **开** |
| `SUS_MOUNT`（隐藏挂载） | ✅ | ✅ |
| `SPOOF_UNAME`（伪装内核版本） | ✅ | ✅ |
| `SPOOF_CMDLINE`（伪装启动参数） | ✅ | ✅ |
| `SUS_MAP`（隐藏内存映射） | ✅ | ✅ |
| `HIDE_KSU_SUSFS_SYMBOLS` | ✅ | ✅ |
| `OPEN_REDIRECT` | ❌ | ❌ |
| `SUS_KSTAT` | ❌ | ❌ |
| `SUS_OVERLAYFS` | ❌ | ❌ |

**结论**：导致图片加载失败的是 `OPEN_REDIRECT`、`SUS_KSTAT`、`SUS_OVERLAYFS` 三者之一（未再细分，因为对使用影响不大）。

## 现在能做什么隐藏

配合 `ksu_susfs` 工具（在 `/data/adb/ksu/bin/`）：

```bash
# 隐藏路径（最常用）
ksu_susfs add_sus_path /data/adb
ksu_susfs add_sus_path /data/adb/modules

# 隐藏挂载点
ksu_susfs add_sus_mount /data/adb/modules

# 隐藏内存映射里的库
ksu_susfs add_sus_map /data/adb/modules/xxx/lib.so

# 伪装 uname
ksu_susfs set_uname '4.19.325-cip136-st20-perf-g078365e5318d' '#1 SMP PREEMPT Thu Nov 26 21:48:42 EET 2026'

# 伪装 /proc/cmdline（主要用于把 verifiedbootstate=orange 改成 green）
ksu_susfs set_cmdline_or_bootconfig /path/to/spoofed_cmdline
```

## 包含

| 组件 | 版本 |
|---|---|
| 内核 | 4.19.325-cip136-st20-perf-g078365e5318d |
| KernelSU-Next | 3.4.2（内联，手动钩子） |
| SUSFS | 2.2.0（选择性功能，见上表） |
| InitRC-Shim | `ksu_rc_blob.h`，同长度替换 `init.rc` |
| 强化 | LTO + CFI + SHADOW_CALL_STACK（与官方一致） |

内核版本串与 crDroid 2026-11-26 包完全一致，`/vendor` 下的 `.ko` 正常加载。

## 产物

`ak3-kebab-cip136-v1.3.0.zip` — 27,229,055 字节

```
sha256: 6ba543f25c863156255bee5c2d1d6d445a383cac8fcadd81fdfb52ba7410cde1
```

## 安装

**前提**：已刷 crDroid 17.0-20261126，bootloader 已解锁。

```bash
adb reboot recovery
# recovery → Apply update → Apply from ADB
adb sideload ak3-kebab-cip136-v1.3.0.zip
# 重启
```

首次开机会慢（3–10 分钟），不要强制关机。

## 验证

```bash
adb shell uname -r
# 4.19.325-cip136-st20-perf-g078365e5318d

adb shell su -c id
# uid=0(root)

# 确认 SUS_PATH 可用
adb shell su -c 'ksu_susfs add_sus_path /data/adb && echo SUPPORTED'
```

图片加载：打开 Spotify 或 Nagram，封面/头像应正常显示。

## 回滚

刷回 crDroid ROM 恢复官方内核：

```bash
adb sideload crDroidAndroid-17.0-20261126-kebab-v13.1.zip
```

注意 gapps 会被一并冲掉，需要重刷。

## 构建来源

- 内核树：[crdroidandroid/android_kernel_oneplus_sm8250](https://github.com/crdroidandroid/android_kernel_oneplus_sm8250) `17.0` @ `078365e53`
- KernelSU-Next：`singularity-legacy-ksu342` @ `3e4677584`
- SUSFS：2.2.0，从 Singularity 移植
- 配置：从 ROM 内核 `IKCONFIG` 提取 + `configs/kebab-ksu-susfs.fragment`
- 工具链：clang 23.1.5 / LLD，LTO + CFI + SCS 与官方一致
- 构建标记固定为 `zysftd@kebab`；源码在纯 ASCII 路径编译，
  镜像内不含构建机的用户名、主机名或家目录路径

## 已知限制

- **只适配 cip136-st20 这一基线**，crDroid 下次升内核需要重新改基。
- `init.rc` blob 与 ROM 绑定，ROM 的 `init.rc` 变化后必须 `--regen-rc`。
- 未包含 Singularity 的调优（ICC 重写、OPP 降压等），基于官方树。
- 无 `OPEN_REDIRECT` / `SUS_KSTAT` / `SUS_OVERLAYFS`，因此不能用「打开重定向」和「文件属性伪装」。
- 内核管不到的用户态痕迹：Zygisk 的 logcat 输出、应用广播行为。
- 硬件层面的解锁状态（TEE / Play Integrity）无法伪装。

## 感谢

- **DeepSeek** — 定位单次 `read_iter` 行为、同长度 `init.rc` 替换方案、
  内核补丁、SUSFS 移植、LTO/CFI 构建修复、图片加载问题的逐构建二分
- [LineageOS](https://github.com/LineageOS/android_kernel_oneplus_sm8250) /
  [crDroid](https://github.com/crdroidandroid) — kebab 4.19 树
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) — 内核内 root
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) — root 痕迹隐藏
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3) — 免重打包写入
- [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext) /
  [Vector](https://github.com/JingMatrix/Vector) — 用户态部分
