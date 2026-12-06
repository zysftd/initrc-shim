## 一加 8T (kebab) — crDroid 13.x 内核，2026-12-06 (v1.2.0)

基于 crDroid 官方 `17.0` 内核树，适配 **crDroid 17.0-20261126**。

本版修掉了两个真实缺陷，并修复了**图片/封面加载失败**的问题。

## 修了什么

### 1. 构建配置丢失 LTO / CFI / SHADOW_CALL_STACK

之前的版本在配置阶段没有传 `CC=clang LD=ld.lld`，而 Kconfig 对 LTO 的依赖是：

```
config LTO_CLANG
	depends on CC_IS_CLANG && LD_IS_LLD
```

于是 LTO 被判定不满足而丢弃，依赖它的 `CFI_CLANG` 和 `SHADOW_CALL_STACK` 也跟着消失。

| 配置 | 官方内核 | 旧版本（错误） | 本版 |
|---|---|---|---|
| `CONFIG_LTO` | y | **NONE** | y |
| `CONFIG_CFI` | y | **未设置** | y |
| `CONFIG_SHADOW_CALL_STACK` | y | **未设置** | y |

镜像体积也印证了这点：官方 54 MB，旧版本 49 MB，本版 55 MB。

`build.sh` 已修正，配置阶段现在会带上 `CC`/`LD`。

### 2. 图片与封面无法加载（SUSFS 子功能）

现象：Spotify 的文字内容（歌单名、歌手）正常，但专辑封面几乎全为占位图；Nagram 头像同样失败，文字消息正常。

排查过程（同一设备、同一检测方式，共 8 次构建对比）：

| 构建 | KSU | SUSFS | 编译器 | 结果 |
|---|---|---|---|---|
| 官方内核 | — | — | clang 22 | ✅ |
| 纯官方源码 | — | — | clang 23 | ✅ |
| KSU only | ✅ | — | clang 23 | ✅ |
| KSU + SUSFS 全功能 | ✅ | 全开 | clang 23 | ❌ |
| KSU + SUSFS 核心only | ✅ | 全关 | clang 23 | ✅ |
| **KSU + SUSFS 选择性** | ✅ | 见下 | clang 23 | ✅ |

结论：**与 clang 版本、LTO、CFI 无关，是 SUSFS 中四个会改变文件读写结果的功能之一。**

本版关闭：

- `CONFIG_KSU_SUSFS_SUS_PATH`（隐藏路径）
- `CONFIG_KSU_SUSFS_OPEN_REDIRECT`（打开重定向）
- `CONFIG_KSU_SUSFS_SUS_KSTAT`（伪装 stat）
- `CONFIG_KSU_SUSFS_SUS_OVERLAYFS`（overlayfs 特化）

保留：

- `CONFIG_KSU_SUSFS_SUS_MOUNT`（隐藏 KSU 挂载）
- `CONFIG_KSU_SUSFS_SPOOF_UNAME`（伪装内核版本）
- `CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG`（伪装启动参数）
- `CONFIG_KSU_SUSFS_SUS_MAP`（隐藏内存映射）
- `CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS`（隐藏内核符号）
- `CONFIG_KSU_SUSFS_HAS_MAGIC_MOUNT`

**代价**：不能再按路径隐藏文件（这台设备的隐藏列表本来就是空的，实际影响有限）。
**收益**：图片、头像、封面恢复正常。

配置片段已保存为 `configs/kebab-ksu-susfs.fragment`，可复现。

### 3. SELinux context 探测（沿用 v1.1.3）

- 移除 `ksu_selinux_hide_state_for_current()` 占位实现及其 3 处调用
- 移除 manual-hook 内核上跳过两个 write hook 的 guard
- 隐藏列表补上 `xposed_file`

实测：探测的 10 个 privileged context 全部返回 `NORMAL_EINVAL`，
`Context validity oracle` 从 `11`（接受）变为 `00`（拒绝）。

## 包含

| 组件 | 版本 |
|---|---|
| 内核 | 4.19.325-cip136-st20-perf-g078365e5318d |
| KernelSU-Next | 3.4.2（内联，手动钩子） |
| SUSFS | 2.2.0（选择性功能，见上） |
| InitRC-Shim | `ksu_rc_blob.h`，同长度替换 `init.rc` |

内核版本串与 crDroid 2026-11-26 包完全一致，`/vendor` 下的 `.ko` 正常加载。

## 产物

`ak3-kebab-cip136-v1.2.0.zip` — 27,229,387 字节

```
sha256: 10d0fb399da7ba9b3685c9e5894c98ce672afa2d0bc85f66336453b2dd7794d6
```

## 安装

**前提**：已刷 crDroid 17.0-20261126，bootloader 已解锁。

```bash
adb reboot recovery
# recovery → Apply update → Apply from ADB
adb sideload ak3-kebab-cip136-v1.2.0.zip
# 重启
```

首次开机会慢（3–10 分钟），不要强制关机。

## 验证

```bash
adb shell uname -r
# 4.19.325-cip136-st20-perf-g078365e5318d

adb shell su -c id
# uid=0(root)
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
- SUSFS 的路径隐藏功能不可用（见上文）。
- 内核管不到的用户态痕迹：Zygisk 的 logcat 输出、应用广播行为。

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
