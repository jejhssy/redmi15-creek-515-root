# 红米 15（creek）OS4.0.1.0 临时 root（CVE-2026-99235）

**简体中文** | [English](USAGE_en.md)

目标内核：`5.15.211-android13-8-00076-gdafddb0e137a-ab16965219`（OS4.0.1.0.XBOMIXM，高通 holi/khaje 平台）
漏洞：**CVE-2026-99235**（tracefs hist `field_var` UAF → static_call 8 字节写）
免解 BL、不刷机、不改分区；**临时 root，重启失效**。

## 零、安卓 APK（不用电脑，Shizuku 无线调试授权，English UI）

1. 手机上装好 **Shizuku**，按提示在「无线调试」里启动服务（Android 11+ 全程无线）。
2. 安装 **`redmi15_root.apk`**（应用名「Redmi 15 Root」，v1.1.0 英文界面），打开后允许 Shizuku 权限。
3. 手机上需已装一个管理器（SukiSU / KernelSU 等，按签名识别）；App 会自动选中
   `Redmi 15 (creek)-5.15.211-...` 这个内置 profile。
4. 点「One-tap root（一键提权）」，约 10~90 秒。成功后弹窗提示 uid=0，`su -c id` 可用。
5. 失败时在 Features 页分享调试日志 ZIP 发回来。

APK：`apk/redmi15_root.apk`（3.0 MB，English UI v1.1.0，包名 `com.wmdhs.redmi15`，md5 `6b05659bcae62902b7b32fe67b353435`）
原理同 PC 版：App 通过 Shizuku 以 shell(uid 2000) 运行内嵌 `mi_redmi15_root`（先 `mkprofile auto` 再 `run`），并推送/装载管理器 LKM。

## 一、最省事：Windows 双击

1. 手机开「开发者选项 → USB 调试」，USB 连电脑，手机上点允许调试。
2. 电脑有 adb（PATH 里，或把 `adb.exe` 放本目录）。
3. 双击 **`redmi15_root.bat`**。
   - 第 1 步：`mkprofile auto` 泄漏 KASLR slide（约几秒）
   - 第 2 步：跑 exploit（约 10~90 秒）→ 拿 uid 0 + 装 KernelSU 内核模块
   - 看到 `ksu: done uid=0 ... enforce=1` 就是成功
4. 之后：
   ```bat
   adb shell /system/bin/su -c id
   ```
   若没反应/提示未授权：打开手机上的 KernelSU → 设置 → 打开 **SuCompat** → 再试。

失败或想抓现场：双击 **`redmi15_diag.bat`**，把生成的 `redmi15_diag` 文件夹发回来。

## 二、命令行（手动）

```bash
adb push mi_redmi15_root redmi15.profile kernelsu-332.ko ksud ksu.apk /data/local/tmp/
adb shell chmod 755 /data/local/tmp/mi_redmi15_root /data/local/tmp/ksud
adb shell chmod 644 /data/local/tmp/redmi15.profile /data/local/tmp/kernelsu-332.ko /data/local/tmp/ksu.apk

# 1) 每次开机都要重新泄漏 slide（KASLR 每次开机都变）
adb shell 'cd /data/local/tmp && \
  EK_SCHEME=cve-2026-99235 EK_PROFILE=/data/local/tmp/redmi15.profile \
  EK_RUNTIME=/data/local/tmp/redmi15.runtime \
  ./mi_redmi15_root mkprofile auto'

# 2) 提权（前台跑，日志实时）
adb shell 'cd /data/local/tmp && \
  EK_SCHEME=cve-2026-99235 EK_PROFILE=/data/local/tmp/redmi15.profile \
  EK_RUNTIME=/data/local/tmp/redmi15.runtime \
  EK_UID0=1 EK_NOGATE=1 EK_FAST=1 \
  EK_KO=/data/local/tmp/kernelsu-332.ko EK_KSUD_SRC=/data/local/tmp/ksud \
  EK_MGR=me.weishu.kernelsu \
  ./mi_redmi15_root run'
```

成功后进程会 park 住（占着 fake cred 页），**不要 kill**，关终端/拔线没事；重启是唯一清理方式。

## 三、文件

| 文件 | 说明 |
|---|---|
| `mi_redmi15_root` | exploit 引擎（juzi-spin，aarch64 静态，CVE-2026-99235 方案） |
| `redmi15.profile` | 本机 profile（bootsym 从 boot.img 推出来的全部符号 + 14 个 slide 锚点 + 286 个模块导入符号） |
| `kernelsu-332.ko` | KernelSU 3.3.2 内核模块（GKI android13-5.15，引擎会按本机 vermagic + 符号重链接） |
| `ksud` / `ksu.apk` | KernelSU 用户态 / 管理器 APK（v3.3.1） |
| `redmi15_root.apk` | 安卓 App（Shizuku 授权后手机端直接跑，不用电脑） |
| `redmi15_root.bat` | Windows 一键提权 |
| `redmi15_diag.bat` | 诊断抓日志（只跑安全的 `mkprofile auto`，不触发 UAF） |

md5：

```
acc3ecde16b5c49f502410b18afe7ac5  mi_redmi15_root
4de9e9513f53940d3c61c28cc07fe28a  redmi15.profile
28832c5aafdfaeb0beae240d1c80b3ff  kernelsu-332.ko
b7b87ee9dc0e57a393a28d88055e06fa  ksud
c8d438ea5948522bfb5911da6ff3d91e  ksu.apk
```

## 四、为什么是这个漏洞（boot 核对结果）

`boot.img`（`OS4.0.1.0.XBOMIXM/root_files/boot.img`）：

- `ANDROID!` v4，kernel_size = 0x2d70a00（47,647,232），内核为**未压缩 ARM64 Image**
- 内核版本：`5.15.211-android13-8-00076-gdafddb0e137a-ab16965219`
- vendor_boot cmdline：`mtdoops.fingerprint=creek:13/OS4.0.1.0.XBOMIXM:user` → 设备 `creek`，build `OS4.0.1.0.XBOMIXM`
- 与 `OS4.0.1.0.XBOMIXM.txt` 里的 `kernel_version` / `pre-device` / `post-build-incremental` 完全一致 ✅

两个旧漏洞在这个内核里都已修掉（反汇编确认）：

- **CVE-2026-43499**（futex PI，5.10 ghostlock 用的）：`remove_waiter` 已用 `waiter_task = waiter->task`
  （`ldr x20,[x23,#0x30]` → `pi_lock` 0x884 / `pi_blocked_on` 0x8b0），不再是 `current`
- **CVE-2026-98260**（exec + POSIX CPU timer，Pad 7 6.1 用的）：`begin_new_exec` 里的
  `posix_cpu_timers_exit/exit_itimers/flush_itimer_signals` 已经挪到 `de_thread()` 之后、
  `unshare_files/exec_mmap` 之前（即 acb03d388181 的修法）

**CVE-2026-99235** 仍在：上游修复在 5.15.224，本机是 5.15.211；BTF 里 `field_var_hist`
仍是未修复布局 `{hist_data, cmd}`（16 字节），且 `hist_trigger_data` 等 13 个结构体布局
与 5.15.197 移植版完全一致（0x7e8 / event_file 0xe0 / field_var_hists 0x3d8 / ...）。

## 五、原理

1. 在 `power/suspend_resume` 建 H1 hist，在 `kmem/rss_stat` 建带 `onmatch` 的 H2 hist
2. 删 H1 → 释放 `hist_trigger_data`（kmalloc-2048），H2 的 `field_var_hist` 仍悬垂指向它
3. 用 1600 字节 AF_UNIX `SOCK_DGRAM` skb 重占并伪造 `trace_event_file` / `trace_event_call` / `tracepoint`
4. 删 H2 → `tracepoint_probe_unregister` → `tracepoint_update_call` → `__static_call_update`
   → 一次受控 8 字节写：`*(u64 *)tp->static_call_key = tp->iterator`
5. 五笔写：`ok_to_free_tracepoints=0` → `selinux_state.enforcing=0` → `task->real_cred` / `task->cred`
   → 换成 uid 0 + 全 caps 的 fake cred → 恢复 enforcing
6. 引擎按 profile 里的 vermagic + 286 个导入符号把 `kernelsu-332.ko` 重链接后用 `init_module` 装载
   → `/system/bin/su`（u:r:ksu:s0）

## 六、来源 / 许可

- exploit 引擎：[wmdhs12138/CVE-2026-99235-vivo-5.15.197](https://github.com/wmdhs12138/CVE-2026-99235-vivo-5.15.197)（MPL-2.0；
  上游 `Aoki-Shinshi/CVE-2026-99235`、`Subtle-profound/CVE-2026-99235` ExtractKit）
- `redmi15.profile` 由 repo 内 `src/helpers/bootsym.c`（host 编译）直接从本机 `boot.img` 生成
- KernelSU 用户态 / 模块 / 管理器：`tiann/KernelSU` v3.3.1 / 3.3.2（GPL-3.0）
- 本机移植目录：`/data/redmi15-root/`
