# BRENE 中文版

BRENE 的简体中文本地化分支，是一个面向 KernelSU、由 SUSFS 提供内核能力支持的 Root 隐藏模块。

本分支同步上游功能，并为 WebUI 提供中英文双语支持。当前同步基线为上游 **v0.0.79**，fork 版本为 **v0.0.79**。

[下载最新版本](https://github.com/lvdao222/BRENE/releases/latest) · [更新记录](./CHANGELOG.md) · [开发与同步说明](./README.zh.md) · [上游项目](https://github.com/rrr333nnn333/BRENE)

![中文 WebUI 首页](./images/zh-home.png)

## 主要特性

- 完整的简体中文 WebUI，可在「设置 → 语言」中切换 English / 简体中文
- 语言选择保存在本机，切换语言后动态内容会同步重绘
- 沿用上游的路径隐藏、挂载隐藏、应用目录隐藏及属性伪装等功能
- 保留 fork 对 mksh、脚本 shebang 和非标准 `/sdcard` 路径隐藏问题的修复
- 设置页展示汉化维护者署名、修改声明及源码入口
- 发布包包含完整源码入口与 AGPL-3.0 `LICENSE`

上游 v0.0.79 恢复了已验证启动哈希伪装，新增 BreZygisk Unmount 开关和隐藏 ADB socket，并更新了检测项与模块列表；`Strong Keyboxes` 作为固定英文术语原样保留，不译作“强健 Keybox”或“强键 Keybox”。

## 安装与更新

1. 从 [Releases](https://github.com/lvdao222/BRENE/releases/latest) 下载最新的 `BRENE-*-zh.zip`。
2. 在 KernelSU 模块管理器中刷入该 zip。
3. **首次安装后重启设备**。
4. 已安装本模块的用户更新后可直接热重载，**无需重启**。模块管理器也会通过 [update.json](./update.json) 检查新版本。

本模块需要已经集成 SUSFS 的内核。上游 v0.0.79 列明支持 SUSFS 2.2.0、2.3.0、2.4.0 及 2.5.0；其他版本是否可用取决于对应内核实现。

## 与上游的关系

本仓库是上游 BRENE 的修改版，不是官方分支：

- 上游：`rrr333nnn333/BRENE`
- 本 fork：`lvdao222/BRENE`
- 上游原作者署名保留在 `module/module.prop`
- 汉化与 fork 修改记录见 [CHANGELOG.md](./CHANGELOG.md)

每次同步上游时，都会保留汉化标记、语言切换和 fork 兼容性修复，并通过脚本检查缺词、漏翻与静态资源完整性。

## 开发与校验

开发、上游同步、i18n 规范和打包流程见 [开发与同步说明](./README.zh.md)。

发布前会执行以下检查：

```sh
node tools/check-i18n.mjs
python tools/check-html.py
python tools/pack.py
```

## 致谢

- [BRENE 上游项目](https://github.com/rrr333nnn333/BRENE)
- [KernelSU](https://github.com/tiann/KernelSU)
- [Magisk](https://github.com/topjohnwu/Magisk)
- [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)
- [KOWX712](https://github.com/KOWX712)

## 许可

本项目遵循 [GNU Affero General Public License v3.0](./LICENSE)。本仓库是基于上游 BRENE 的修改版，同样以 AGPL-3.0 发布，并保留上游许可证、作者署名及相关声明。

分发修改版时，请同时提供本仓库的完整对应源码与许可证副本。
