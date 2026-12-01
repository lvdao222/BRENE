# Changelog

# Supports SuSFS 2.2.0 and 2.3.0+

- fix: 隐藏非标准 /sdcard 路径：例外清单写全路径不生效
- fix: 隐藏非标准 /sdcard 路径：目录被递归隐藏后显示成 0 字节空文件
- add: 隐藏非标准 /sdcard/Android 路径：支持例外清单
- fix: Hide KernelSU directories: KernelSU manager crash
- add: webui: Re-Malwack module (Recommended)
- improve: better use "cmd package" instead of "pm"
- drop: Spoof /proc/[cmdline|bootconfig]: NON-GKI support
- drop: KernelSU kernel version check
- improve: only install on SuSFS 2.2.0, 2.3.0 and 2.4.0+
- improve: disable other SuSFS module
- add: webui: FuseHide module (Incompatible module)
- add: webui: Tricky Store / TEESimulator-RS / AlwaysStrong (Incompatible modules)
- improve: remove HMA OSS app external directory (temp)
