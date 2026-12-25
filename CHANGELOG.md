# Changelog

## v0.0.79

- 同步上游 BRENE v0.0.79：恢复验证启动哈希伪装，新增 BreZygisk Unmount 与隐藏 ADB socket，并更新模块检测列表及界面
- webui: 补齐新增功能的中英文文案与错误提示，`Strong Keyboxes` 保留英文品牌名称
- 保留 fork 的 mksh/POSIX、脚本 shebang 和非标准 `/sdcard` 路径隐藏修复，并维持递增的 `versionCode`

## v0.0.78

- 同步上游 BRENE v0.0.78：支持 SUSFS 2.2.0–2.5.0、新增 post-boot 阶段并更新检测项
- webui: 新增检测向量与推荐项翻译，移除已验证启动哈希及已下线模块条目
- 保留 fork 的 mksh/POSIX、脚本 shebang 和非标准 `/sdcard` 隐藏修复，并迁移至 `post-boot.sh`
- 设置页新增汉化维护者署名、AGPL-3.0 声明与修改版源码入口；模块包附带 `LICENSE`

## v0.0.77.2

- fix: `utils.sh` 兼容 mksh —— `read ... < <(...)` 是 bash 专属进程替换，
  `/system/bin/sh`（mksh）直接语法报错，导致 `brene_sus_path`、
  `brene_sus_path_loop`、`update_config_date` 等函数全部未定义，
  boot-completed 后半段静默失效
- fix: 模块脚本 shebang `#!/bin/bash` → `#!/system/bin/sh`（系统里没有 bash）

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
