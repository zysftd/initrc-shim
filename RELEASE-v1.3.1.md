## 一加 8T（kebab）· crDroid 13.2 · v1.3.1

适配 `crDroidAndroid-17.0-20261223-kebab-v13.2.zip`。已在一加 8T 上刷入，机主反馈启动和使用正常。

### 修复模块兼容性

12 月 23 日的官方 ROM 沿用了 11 月 26 日的内核版本串、配置和 `init.rc`。
旧版自定义内核给 `struct seccomp` 加入了 `filter_count`，导致 ROM 自带的
`gspca_main.ko` 所需的 74 个符号中有 47 个 CRC 与内核不匹配。

这棵 4.19 内核树使用 `put_seccomp_filter()`。本版恢复官方结构定义，并移除
KernelSU-Next 在编译时自动写入该字段的步骤。重新构建后，`vermagic` 和
**74 个符号 CRC 全部匹配**。检查范围为该 ROM 自带的 `gspca_main.ko`。

### 构建与校验

- 内核：`4.19.325-cip136-st20-perf-g078365e5318d`
- 基线：[crDroid 17.0 @ 078365e5318d](https://github.com/crdroidandroid/android_kernel_oneplus_sm8250/commit/078365e5318de0a30a41f9707070b610bcd20f13)
- 工具链：Clang / LLD 23.1.7，沿用 v1.3.0 配置
- AnyKernel3 包：`ak3-kebab-crdroid-13.2-20261223.zip`（27,229,266 字节）
- SHA-256：`80706bb1c33facd84c4f684b5b63bc98d9c08207f59c819f6191c9372cd08d8b`

仅在上述 ROM 版本上测试。刷入前保留同版本的原厂 `boot.img`，以便回滚。
