# 修复：隐藏非标准 /sdcard 路径把目录变成空文件

适用版本：`v0.0.77.1`（本 fork）

## 症状

打开「隐藏非标准 /sdcard 路径」后：

- 该保留的目录也变成 **0 字节空文件**
- 连文件夹本身都变成空白文件
- 例外清单里写全路径**完全不生效**

## 根因一：例外清单只认裸名字

`boot-completed.sh` 传进去的是 basename：

```bash
name=$(basename "${i}")
if is_excluded "$name"; then continue; fi
```

而 `is_excluded()` 里是 `case "$target" in $line)`，所以 `$line` 必须写成
裸名字（`Fox`）。写成 `/storage/emulated/0/Fox` 永远匹配不上 ——
用户越"规范"地写全路径，越失效。

## 根因二：`add_sus_path_loop` 是递归隐藏

SUSFS 的 `add_sus_path_loop` 会把**该路径及其所有子路径**一起隐藏，
并且它不检查路径是否存在。

被隐藏的路径在 FUSE 层被重定向到 `..5.u.S`，`stat()` 返回 0 字节，
于是文件管理器把「被隐藏的目录」画成「一个空文件」。

这就是「文件夹变成空白文件」的来源。

## 修法

### 1. `is_excluded()` 同时匹配全路径和裸名字

```bash
is_excluded() {
	[ -f "${EXCEPTIONS_FILE}" ] || return 1

	local target="$1"
	local base line
	base=$(basename "${target}")

	while IFS= read -r line || [ -n "$line" ]; do
		line="${line#"${line%%[![:space:]]*}"}"
		line="${line%"${line##*[![:space:]]}"}"
		[[ -z "${line}" || "${line}" == "#"* ]] && continue

		case "${target}" in ${line}) return 0 ;; esac
		case "${base}" in ${line}) return 0 ;; esac
	done < "$EXCEPTIONS_FILE"

	return 1
}
```

现在三种写法都认，还顺手支持了通配符：

```
Fox                       # 裸名字
/storage/emulated/0/MT    # 全路径
Winlator*                 # 通配符
My Documents              # 带空格
```

同时会裁剪首尾空白，所以手写时多打几个空格也不影响。

### 2. 非标准路径改成非递归隐藏

```bash
# 原来
brene_sus_path_loop "${i}"
# 改成
brene_sus_path "${i}"
```

`add_sus_path` 只隐藏该路径本身，目录里的子项仍然可见，
不会再出现「整个文件夹消失」。

### 3. `/sdcard/Android` 也加上例外清单

原来这一段完全没有例外机制，只会保留 `data` / `media` / `obb`，
其余全部递归隐藏。现在支持：

```
/data/adb/brene/hide_non_standard_sdcard_android_paths_exceptions.txt
```

格式与上面一致。

## 例外清单位置

| 清单 | 作用范围 |
| --- | --- |
| `/data/adb/brene/hide_non_standard_sdcard_paths_exceptions.txt` | `/sdcard/*` |
| `/data/adb/brene/hide_non_standard_sdcard_android_paths_exceptions.txt` | `/sdcard/Android/*` |

两个文件不存在也没关系，会按「没有例外」处理（但**不会**再递归隐藏）。

## 生效方式

改完重启，或者直接重跑：

```bash
su -c 'sh /data/adb/modules/brene/boot-completed.sh'
```

注意：`brene_sus_path` 只是**新增**规则，旧的递归规则仍在内存里。
要让旧的递归规则消失，必须重启。

## 验证

```bash
# 看当前登记了哪些 sus_path
su -c '/data/adb/ksu/bin/susfs show sus_path' 2>/dev/null

# 从应用视角看某个目录还在不在
su -c 'su 10000 -c ls /sdcard/Fox'
```

如果 `susfs show sus_path` 里还有旧的递归项，重启即可清空。
