# MIDI、速度与拍号 / MIDI

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/midi.md)

<a id="create_midi_clip"></a>

## 17 确定 MIDI 片段边界 · `studio.create_midi_clip`

先核实目标为可接收 MIDI 的轨道。起止为工程刻度，末端大于起点。例中的长度只表示刻度差。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "startTick": 0,
  "endTick": 1920,
  "name": "Phrase"
}
```

**核对**　检查回执中的实体标识。用时间线读回起点与范围，之后把片段标识传给音符工具。

**遇到问题**　不要用毫秒直接填刻度。创建后无声先看是否已写入音符并分配乐器。

[练习 / Try this](../../Prompts/midi.md#create_midi_clip)

<a id="list_midi_notes"></a>

## 18 按源区间读取音符 · `studio.list_midi_notes`

指定片段和源刻度区间，按页读音符。先确认片段的可见起点、循环和移调，再对照卷帘。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "clipId": "C",
  "firstTick": 0,
  "lastTick": 1920,
  "offset": 0,
  "limit": 50
}
```

**核对**　从 notes 保存音符 id、起点、时长、音高和力度等。hasMore 为真时推进 offset，每页最多 100 条。

**遇到问题**　空页先核对源坐标、裁剪与偏移，不要把循环重复听到的每一遍都当成独立音符。

[练习 / Try this](../../Prompts/midi.md#list_midi_notes)

<a id="edit_midi_notes"></a>

## 19 写入或更改音符 · `studio.edit_midi_notes`

add 写全音符属性。update 还要带原 id 并保留未改字段。remove 只给 kind 和 id。通道用 0 至 15，音高与两种力度用 0 至 127。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "clipId": "C",
  "edits": [
    {
      "kind": "add",
      "startTick": 0,
      "durationTicks": 240,
      "channel": 0,
      "pitch": 60,
      "velocity": 88,
      "releaseVelocity": 48,
      "muted": false
    }
  ]
}
```

**核对**　检查回执和实体标识，再读回同段 notes。示例写入一个非静音音符，试听前核实输出。

**遇到问题**　时长至少一个刻度。共享素材先检查其他放置位置，避免一次修改影响多个乐句。

[练习 / Try this](../../Prompts/midi.md#edit_midi_notes)

<a id="list_midi_cc"></a>

## 20 查控制器曲线 · `studio.list_midi_cc`

controller 是控制器号。先分开查调制与踏板，再按源刻度和通道匹配目标。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "clipId": "C",
  "controller": 1,
  "firstTick": 0,
  "lastTick": 1920,
  "limit": 50
}
```

**核对**　从 points 记录身份、位置、数值与形状。按 hasMore 翻页，保留原对象身份供编辑。

**遇到问题**　没有点先查控制器编号和源区间。轨道插件自动化要另读参数曲线。

[练习 / Try this](../../Prompts/midi.md#list_midi_cc)

<a id="edit_midi_cc"></a>

## 21 增删控制器点 · `studio.edit_midi_cc`

add 给通道、源刻度和 0 至 127 的值。update 再带 identity，内含 kind 和 id。remove 只带动作和身份。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "clipId": "C",
  "controller": 1,
  "edits": [
    {
      "kind": "add",
      "channel": 0,
      "sourceTick": 240,
      "value": 64,
      "shape": {
        "kind": "linear"
      }
    }
  ]
}
```

**核对**　回读控制器，在目标位置前后试听。线性过渡要与下一点一起检查。

**遇到问题**　区分 point 和 event 身份。踏板开关优先检查阶梯变化，错误斜坡会改变跨越阈值的位置。

[练习 / Try this](../../Prompts/midi.md#edit_midi_cc)

<a id="set_tempo"></a>

## 22 设置工程速度 · `studio.set_tempo`

输入每分钟拍数，允许 20 至 360。先记下原速度和已有速度事件，局部变化使用速度图工具。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "bpm": 96
}
```

**核对**　收到回执后核对时间线和走带显示，比较同一小节的实际时长。

**遇到问题**　工程已有复杂速度图时不要反复写总速度。先读指定小节的事件再决定。

[练习 / Try this](../../Prompts/midi.md#set_tempo)

<a id="edit_tempo_map"></a>

## 23 修改速度事件 · `studio.edit_tempo_map`

在指定工程刻度写入速度。要改指定事件可带 target.id，移除用 remove 加 target.id。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "edits": [
    {
      "kind": "upsert",
      "projectTick": 1920,
      "bpm": 104
    }
  ]
}
```

**核对**　查询操作结果，重新读该范围的 tempos，比较前后事件的位置和速度。

**遇到问题**　目标已被其他编辑替换时重取事件编号。录音对齐工程先在副本试改。

[练习 / Try this](../../Prompts/midi.md#edit_tempo_map)

<a id="edit_time_signatures"></a>

## 24 写入变拍 · `studio.edit_time_signatures`

用工程刻度、分子和分母写入拍号。修改指定项带 target.id，删除用 remove 和目标编号。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "edits": [
    {
      "kind": "upsert",
      "projectTick": 3840,
      "numerator": 3,
      "denominator": 4
    }
  ]
}
```

**核对**　查操作结果，再从 timeSignatures 读回。核对后面两个小节的第一拍及标记落点。

**遇到问题**　示例刻度不保证在你的工程是小节首拍。先按当前节拍定位，再检查分母和相邻事件。

[练习 / Try this](../../Prompts/midi.md#edit_time_signatures)
