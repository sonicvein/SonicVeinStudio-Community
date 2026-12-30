# 插件、混音与自动化 / Mix

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="list_plugins"></a>

## 37 按页浏览可用插件 · 读取

```text
列出可用的钢琴音源候选，把同名的按厂商分开。
```

```text
Find available piano instruments, distinguishing vendors with similar names.
```

同时看扫描目录、运行时可用性和匹配状态。出现在清单里不保证能加载。

[`studio.list_plugins` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/mix.md#list_plugins)

<a id="load_instrument"></a>

## 38 装入或替换乐器 · 修改

```text
把我选定的那款钢琴音源加载到空的钢琴乐器轨。已有音源就停。
```

```text
Load the chosen piano on the empty Piano instrument track. Stop if occupied.
```

用目录返回的真实标识。确认乐器槽有正确实例，再试一个音。

[`studio.load_instrument` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/mix.md#load_instrument)

<a id="insert_effect"></a>

## 39 在指定槽装入效果器 · 修改

```text
在主唱轨指定的空插槽插入刚才选中的压缩器。
```

```text
Insert the selected compressor into the confirmed empty vocal slot.
```

核对轨道、槽位与实例顺序，别把同名的总线效果器当成目标。

[`studio.insert_effect` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/mix.md#insert_effect)

<a id="list_plugin_parameters"></a>

## 40 读取实例参数快照 · 读取

```text
查主唱压缩器里的阈值参数，告诉我当前读数和单位。
```

```text
Inspect the vocal compressor threshold, value and units.
```

核对具体实例。分页读取同一次参数观察，插件未提供单位时不要猜。

[`studio.list_plugin_parameters` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/mix.md#list_plugin_parameters)

<a id="set_plugin_parameters"></a>

## 41 写入一组归一化参数 · 修改

```text
仅将练习实例已确认的 Mix 参数设为归一化值 0.30。
```

```text
Set only the confirmed Mix key to normalized 0.30 and read it back.
```

使用当前观察里的参数键。逐项检查是否入队，重新观察实际结果。0.30 不一定对应界面上的 30%。

[`studio.set_plugin_parameters` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/mix.md#set_plugin_parameters)

<a id="set_track_mix"></a>

## 42 改变推子、声像或开关 · 修改

```text
把房间轨推子设为 −9 dB，不跟随编组，其他轨不动。
```

```text
Set the room fader to −9 dB absolute without following groups.
```

这是目标值，不是再降低 9 dB。默认跟随编组，另查自动化回读。也支持声像、静音与独奏。

[`studio.set_track_mix` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/mix.md#set_track_mix)

<a id="edit_automation"></a>

## 43 观察并编辑自动化曲线 · 读写

```text
只读取这条轨的音量自动化，列出已有节点，不写入。
```

```text
Read this track's gain automation and list points without writing.
```

先核对参数与曲线实例。区分音乐刻度和采样位置。初始参照点可能还没有写入工程。

[`studio.edit_automation` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/mix.md#edit_automation)
