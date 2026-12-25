# BRENE 中文版：开发与同步说明

本文档面向维护本 fork 的开发者，说明仓库结构、上游同步方式、i18n 约定、校验与发布流程。

当前状态：

- 上游基线：**v0.0.79**
- fork 版本：**v0.0.79**
- 支持语言：English / 简体中文
- 许可证：AGPL-3.0

用户安装与功能说明见主 [README.md](./README.md)。

## 仓库结构

```text
module/                模块本体，也是发布 zip 的内容来源
  webroot/             汉化后的 WebUI
    i18n.js            中英文词典、t()、文档翻译与语言切换
    index.html         页面结构、data-i18n 标记及设置页
    script.js          页面逻辑、动态翻译及语言切换后的重绘
    styles.css         上游样式与 fork 新增样式
  post-boot.sh         上游新增的 post-boot 执行阶段
upstream/webroot/      上游 WebUI 原文，只作为三方合并基线
tools/                 同步、检查与打包脚本
dist/                  本地打包产物，不提交到版本库
```

`tools/allow-untranslated.txt` 保存品牌名、模块名、路径等无需翻译的白名单。

## 安装与发布规则

`python tools/pack.py` 会在 `dist/` 生成 `BRENE-<version>-zh.zip`。zip 根目录对应 `module/`，并自动附带仓库根目录的 `LICENSE`。

首次安装后需要重启设备；模块已经安装时，更新后可热重载，无需重启。

GitHub Actions 在推送 `v*` 标签后自动执行：

1. 检查 i18n 词条一致性
2. 检查 HTML 翻译覆盖率
3. 打包模块
4. 上传构建产物并创建 Release

发布新版本时，需要同步更新 `module/module.prop`、`update.json`、`VERSION.json` 和 `CHANGELOG.md`。

## 同步上游

准备上游官方 zip 后执行：

```sh
python tools/sync-upstream.py BRENE-v0.0.79.zip
node tools/check-i18n.mjs
python tools/check-html.py
python tools/pack.py
```

实际同步时把 zip 文件名替换为目标版本：

- `sync-upstream.py` 会用上游覆盖 `module/` 中 WebUI 以外的模块文件
- `webroot/` 使用 `git merge-file` 做 ours / base / theirs 三方合并
- 合并完成后更新 `upstream/` 基线
- 冲突和漏翻内容由检查脚本继续暴露

### 合并后的必查项

上游覆盖脚本会重置 fork 对非 WebUI 文件的修复。每次同步后都应重新检查并移植：

- 脚本 shebang 是否仍兼容 `/system/bin/sh`
- `utils.sh` 是否残留 bash 专属进程替换等 mksh 不支持的写法
- `post-boot.sh` 是否保留非标准 `/sdcard` 路径及例外清单修复
- `module/module.prop` 的 `author`、`updateJson` 和递增后的 `versionCode`

不要直接修改 `upstream/webroot/`。该目录只用于保存上一次同步的上游原文。

## i18n 约定

### 静态文案

在 HTML 元素上添加 `data-i18n="group.key"`，元素保留上游英文作为默认文本。输入框属性和占位符使用：

- `data-i18n-label`
- `data-i18n-placeholder`

### 动态文案

JavaScript 写入 DOM 的文本使用 `t('group.key')`，参数采用 `{name}` 形式。

异步回调中应先保存状态，再由 render 函数调用 `t()`。不要把已经翻译好的字符串缓存起来，否则切换语言后内容不会更新。现有实现通过 `renderers` 和 `rerenderAll()` 重绘动态内容。

### 词典规则

- `i18n.js` 的 `en` 保存英文原文，`zh` 保存中文
- 两份词典的 key 集合必须完全一致
- 占位符名称和数量必须一致
- 品牌名、模块名和文件路径保留原文，并加入 `tools/allow-untranslated.txt`
- `Strong Keyboxes` 必须保留英文原文，不要翻译成“强健 Keybox”“强键 Keybox”等写法

设置页的汉化维护者署名、AGPL 声明和源码链接也属于 i18n 文案。

## 校验与打包

```sh
node tools/check-i18n.mjs
python tools/check-html.py
python tools/pack.py
```

`check-i18n.mjs` 检查缺失词条、en/zh 对称性和占位符；`check-html.py` 检查未翻译的可见文本与属性；`pack.py` 会再次运行两项检查，失败时中止打包。

发布包还需检查：

- `webroot/i18n.js`、`index.html`、`script.js`、`styles.css` 齐全
- `webroot/assets/` 与上游版本字节一致
- `html` 的默认语言标记为 `zh-CN`
- 设置页语言切换与署名入口存在
- `module.prop` 的版本、版本号和更新地址正确
- zip 内包含 `LICENSE`

## 许可与署名

上游与本 fork 均以 AGPL-3.0 发布。保留上游 `LICENSE`、原作者署名及相关声明，不删除或替换上游署名。

本 fork 在 WebUI 中明确展示：

- 汉化与维护者 `lvdao222` 及其 GitHub 主页
- 修改日期与 AGPL-3.0 声明
- 修改版源码地址

正式分发前，应确保远端仓库包含与发布包一致的完整对应源码。
