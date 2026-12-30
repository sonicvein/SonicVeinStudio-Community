# 插件、混音与自动化 / Mix

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/mix.md)

<a id="list_plugins"></a>

## 37 按页浏览可用插件 · `studio.list_plugins`

先读已发现的插件，按格式、类别和 classId 确认目标。翻页传回带 revision 和 offset 的 cursor。

```json
{
  "controlId": "K",
  "limit": 32
}
```

**核对**　保留本轮目录版本供加载时用作 catalogRevision。目录版本和工程修订分别记录。

**遇到问题**　重新扫描后游标可能过期，回到第一页。目录中缺项时先在 Studio 核实安装与扫描结果。

[练习 / Try this](../../Prompts/mix.md#list_plugins)

<a id="load_instrument"></a>

## 38 装入或替换乐器 · `studio.load_instrument`

取乐器类标识并核对目标轨。空位传 true。替换时传 false 和当前 expectedInstanceId，经用户确认后再执行。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "catalogRevision": 4,
  "classId": "I",
  "format": "vst3",
  "expectedEmpty": true
}
```

**核对**　按操作号等待装载完成，重新读轨道与实例，播放已知音高验证路由及音色。

**遇到问题**　目录过期就重新列举。占位变化时重新询问替换目标，不能猜实例号。

[练习 / Try this](../../Prompts/mix.md#load_instrument)

<a id="insert_effect"></a>

## 39 在指定槽装入效果器 · `studio.insert_effect`

从目录取 vst3 或 svx 效果，核实插入顺序和槽索引。替换占用槽须指定 expectedInstanceId 并将 expectedEmpty 设为 false。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "catalogRevision": 4,
  "classId": "E",
  "format": "svx",
  "slot": 0,
  "expectedEmpty": true
}
```

**核对**　等待操作成功，再从该槽读取新实例。用同一段比较插入前后，检查峰值。

**遇到问题**　槽已被移动时重新定位实例。加载失败先查格式、插件类型和宿主状态，不要自动改插到别的槽。

[练习 / Try this](../../Prompts/mix.md#insert_effect)

<a id="list_plugin_parameters"></a>

## 40 读取实例参数快照 · `studio.list_plugin_parameters`

首次定位轨与实例。效果器带 slot，乐器选 instrument。翻页用 observationId、offset、limit。结束时单独传 releaseObservationId 和控制编号。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "kind": "effect",
  "trackId": "T",
  "instanceId": "I",
  "slot": 0,
  "limit": 32
}
```

**核对**　保存观测编号与参数的 keyHex，记录原值。参数显示名称可能相同，修改前核对实例和键。

**遇到问题**　若实例被移除或更换，丢弃旧快照。重新观测后再向用户展示可写参数。

[练习 / Try this](../../Prompts/mix.md#list_plugin_parameters)

<a id="set_plugin_parameters"></a>

## 41 写入一组归一化参数 · `studio.set_plugin_parameters`

使用刚取得的键，值域 0 到 1。打印的 0.35 表示归一化位置，不能直接解释成 0.35 dB。先小幅改变一项。

```json
{
  "controlId": "K",
  "observationId": 3,
  "changes": [
    {
      "keyHex": "00000001",
      "normalizedValue": 0.35
    }
  ]
}
```

**核对**　逐项读 results 中的状态，重新观测实际值，等响度试听后释放快照。

**遇到问题**　部分失败时先比对已经生效的项目。若要恢复，使用保存的原值和有效观测。

[练习 / Try this](../../Prompts/mix.md#set_plugin_parameters)

<a id="set_track_mix"></a>

## 42 改变推子、声像或开关 · `studio.set_track_mix`

gain 用 -144 到 12 dB。pan 指定 side 为 left 或 right，value 在 -1 到 1。mute 和 solo 传 enabled。先明确是否 followGroups。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "edit": {
    "action": "gain",
    "decibels": -3
  },
  "followGroups": false
}
```

**核对**　核查目标与同组轨的状态，播放相同位置对比。需要指定音乐位置时使用 positionTick。

**遇到问题**　邻轨意外变化先看分组和自动化，再查操作结果。恢复前取最新修订。

[练习 / Try this](../../Prompts/mix.md#set_track_mix)

<a id="edit_automation"></a>

## 43 观察并编辑自动化曲线 · `studio.edit_automation`

从 observe 开始。发送需 sendId，插件需 instanceId 和 keyHex。read 续页。apply 传 observationId、timeBase 与 edits，支持 insert、replace、erase。

```json
{
  "controlId": "K",
  "action": "observe",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "kind": "gain"
}
```

**核对**　musical 位置以百万分之一工程 tick 计，sample 用工程采样点。插点由调用方给 pointId。等待操作完成再读曲线，最后 release。

**遇到问题**　先分清初始锚点与已写入的点。目标或时基不匹配时重新观测，避免按普通 tick 写入极短的曲线。

[练习 / Try this](../../Prompts/mix.md#edit_automation)
