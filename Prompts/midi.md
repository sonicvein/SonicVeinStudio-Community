# MIDI、速度与拍号 / MIDI

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="create_midi_clip"></a>

## 17 确定 MIDI 片段边界 · 修改

```text
在钢琴乐器轨的活动播放列表里，从第 1 小节到第 5 小节首拍建一个空片段。
```

```text
Create an empty MIDI clip on Piano from bar 1 to the start of bar 5.
```

需要兼容的乐器轨。返回的是放置实例的 ID。空片段还没有音符。

[`studio.create_midi_clip` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#create_midi_clip)

<a id="list_midi_notes"></a>

## 18 按源区间读取音符 · 读取

```text
列出钢琴片段源数据前四拍的音高、起点和力度，并说明有没有循环。
```

```text
Read the first four source beats and report pitch, time, velocity and looping.
```

源数据每四分音符 960 tick，先查裁剪和移调。源起点可能不在屏幕可见起点。

[`studio.list_midi_notes` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#list_midi_notes)

<a id="edit_midi_notes"></a>

## 19 写入或更改音符 · 修改

```text
只把指定音符的力度改成 82，保留音高和长度。共享源时先停。
```

```text
Change only the specified note velocity to 82. Stop on a shared source.
```

确认是哪个源音符。一次编辑可增删改多音，回读并检查共享实例。

[`studio.edit_midi_notes` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#edit_midi_notes)

<a id="list_midi_cc"></a>

## 20 查控制器曲线 · 读取

```text
列出钢琴片段中通道对应的 CC 64 延音踏板事件。
```

```text
List sustain events by channel for the Piano clip.
```

核对通道、控制器号与事件位置，区分连续点和离散事件。

[`studio.list_midi_cc` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#list_midi_cc)

<a id="edit_midi_cc"></a>

## 21 增删控制器点 · 修改

```text
在练习副本最后一个和弦结束处写入 CC 64 的松踏板值 0。
```

```text
Release CC64 at the end of the last chord in the practice copy.
```

先查已有事件与源共享关系。回读变更前后的控制值，再听尾音。

[`studio.edit_midi_cc` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#edit_midi_cc)

<a id="set_tempo"></a>

## 22 设置工程速度 · 修改

```text
先核对播放头在第 1 小节首拍，再将此处速度设为 100 BPM。
```

```text
Verify the playhead is at 1.1 before setting 100 BPM there.
```

作用于播放头所在位置。有效范围 20–360 BPM，检查后续速度点。

[`studio.set_tempo` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#set_tempo)

<a id="edit_tempo_map"></a>

## 23 修改速度事件 · 修改

```text
在练习副本第 9 小节首拍添加 104 BPM 的速度点，保留后续点。
```

```text
Add 104 BPM at bar 9 in my copy, preserving later tempo changes.
```

先按现有拍号换算位置。检查变化点前一拍、后一拍以及下一处已有变化。

[`studio.edit_tempo_map` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#edit_tempo_map)

<a id="edit_time_signatures"></a>

## 24 写入变拍 · 修改

```text
从第 9 小节起用 3/4，四小节后恢复 4/4。先把两处落点列出来。
```

```text
Plan four bars of 3/4 starting at bar 9, then restore 4/4. Show both locations first.
```

变拍会改变后续小节位置。按新时间图回读两处小节线，勿照搬旧秒数。

[`studio.edit_time_signatures` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/midi.md#edit_time_signatures)
