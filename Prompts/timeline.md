# 轨道、标记与选择 / Timeline

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="create_track"></a>

## 09 创建指定类型的轨道 · 修改

```text
若没有“段落”标记轨，就新建一条同名标记轨。
```

```text
Create a single marker track named Sections only if none exists.
```

先检查同名和类型。查操作的最终结果和新轨 ID，再列轨确认数量。

[`studio.create_track` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#create_track)

<a id="rename_track"></a>

## 10 改名并检查旧名 · 修改

```text
只把唯一的 RoomMic_ST 改成“房间 ST”，保留 RoomMic_M。
```

```text
Rename only the unique RoomMic_ST to Room ST. Leave RoomMic_M untouched.
```

提交时核对原名与修订号。按同一轨道 ID 回读，媒体文件名称另查。

[`studio.rename_track` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#rename_track)

<a id="add_marker"></a>

## 11 在指定标记轨插入位置点 · 修改

```text
在“段落”标记轨第 25 小节第 1 拍加一个“副歌一”，已有就跳过。
```

```text
Add Chorus at 25.1 on Sections unless it already exists there.
```

需要已有标记轨。小节和拍都从 1 开始。该工具创建位置标记，不创建有终点的范围。

[`studio.add_marker` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#add_marker)

<a id="get_selection"></a>

## 12 读取当前选择 · 读取

```text
告诉我现在选中了哪些片段，不改变选择。
```

```text
List selected clips without changing the selection.
```

明确查询的是轨道、片段还是时间范围。不要把轨道高亮当作片段已选。

[`studio.get_selection` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#get_selection)

<a id="set_selection"></a>

## 13 替换指定范围的选择 · 选择

```text
只选中 Kick_In 和 Kick_Out 两条轨，不独奏、不静音。
```

```text
Select only Kick_In and Kick_Out. Leave solo and mute alone.
```

对照轨头高亮。选择变化不写入工程编辑历史，要恢复需先记住原选择。

[`studio.set_selection` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#set_selection)

<a id="edit_clips"></a>

## 14 移动、复制、拆分和调整片段 · 修改

```text
把指定练习片段在同一轨上向后移一小节，先列出受影响对象。
```

```text
Plan moving this practice clip one bar later on the same track. List affected objects first.
```

核对起止位置、重叠和联动范围。此工具也能处理部分 AI 音符操作，提交后查任务结果。

[`studio.edit_clips` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#edit_clips)

<a id="undo"></a>

## 15 撤销上一项编辑 · 历史

```text
我确认上一项就是刚才的轨道改名。请撤销一步，回读轨名。
```

```text
I verified the last edit was our rename. Undo once and check that track.
```

作用于工程最近一条历史，不按 Agent 或轨道筛选。不清楚上一项时先停。

[`studio.undo` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#undo)

<a id="redo"></a>

## 16 重做刚撤销的编辑 · 历史

```text
刚才只撤销了那次改名。请重做一步并报告实际轨名。
```

```text
Redo the rename we just undid if no intervening edits occurred.
```

先确认没有插入其他编辑。重做作用于当前历史，不等于再次发送原命令。

[`studio.redo` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/timeline.md#redo)
