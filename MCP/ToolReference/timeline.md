# 轨道、标记与选择 / Timeline

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/timeline.md)

<a id="create_track"></a>

## 09 创建指定类型的轨道 · `studio.create_track`

request 里指定 role 和 count。音频轨可指定布局，乐器绑定要用本机可用的标识。文件夹成员以 folderMembers 中的 id 指定。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "request": {
    "role": "midi",
    "count": 1,
    "name": "Sketch"
  }
}
```

**核对**　按返回的操作编号查结果，再按类型和名称找到新轨。新建 MIDI 轨后要检查乐器或外部输出。

**遇到问题**　创建失败先减至一轨，核实轨道类型、布局和绑定。新轨无声先检查发声路径，不要重复建轨。

[练习 / Try this](../../Prompts/timeline.md#create_track)

<a id="rename_track"></a>

## 10 改名并检查旧名 · `studio.rename_track`

把刚读出的原名原样放进 expectedName。用 trackId 选择对象，name 填新名。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "expectedName": "Sketch",
  "name": "Verse"
}
```

**核对**　核对回执后重新读取该轨，确认名称变化且轨道标识没有变。

**遇到问题**　原名不匹配说明现场有变化。向用户展示当前名字，确认后再决定是否改名。

[练习 / Try this](../../Prompts/timeline.md#rename_track)

<a id="add_marker"></a>

## 11 在指定标记轨插入位置点 · `studio.add_marker`

从轨道列表选择标记轨。小节与拍号均从 1 起算。例子在第五小节第一拍标记主歌。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "name": "Verse",
  "bar": 5,
  "beat": 1
}
```

**核对**　在时间线的 markers 中检查轨、名称和位置。需要范围结束点时另在 Studio 中编辑。

**遇到问题**　检查该小节实际拍数。多条标记轨同名时用轨道标识复查，切勿重复插入。

[练习 / Try this](../../Prompts/timeline.md#add_marker)

<a id="get_selection"></a>

## 12 读取当前选择 · `studio.get_selection`

按 tracks、clips、time 或 piano_notes 分开读取。批量修改前先读轨道，再读片段，最后确认时间范围。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "scope": "clips",
  "limit": 20
}
```

**核对**　记录选中对象和焦点。响应提供分页游标时原样作为 cursor 续读，并保持相同 scope 和版本。

**遇到问题**　鼠标改变选择后原游标可能过期。重新读取，不能凭之前选中的轨道推断当前音符。

[练习 / Try this](../../Prompts/timeline.md#get_selection)

<a id="set_selection"></a>

## 13 替换指定范围的选择 · `studio.set_selection`

轨道用 trackIds，可给 anchorId 和 focusId。片段用 clipIds，可区分 explicitIds 与 followGroups。时间用起止纳秒和 sourceTrackIds，清空用 clear 为 true。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "selection": {
    "scope": "tracks",
    "trackIds": [
      "T"
    ],
    "focusId": "T"
  }
}
```

**核对**　在同一 scope 回读。卷帘用 activeClipId 加 domain，区分 midi、ai、occurrences 和 clear。循环出现项采用读回的完整定位信息。

**遇到问题**　若焦点轨不在所选范围，重新确定成员。切换活动片段后不要重用先前的音符列表。

[练习 / Try this](../../Prompts/timeline.md#set_selection)

<a id="edit_clips"></a>

## 14 移动、复制、拆分和调整片段 · `studio.edit_clips`

move 或 copy 以锚片段确定新起点。resize 给边和时间差，split 给起止时间，create 给目标轨和起止时间。跨类型复制先评估信息丢失。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "edit": {
    "action": "copy",
    "anchorClipId": "C",
    "clipIds": [
      "C"
    ],
    "targetTrackId": "T",
    "startNanoseconds": 4000000000,
    "followGroups": false
  }
}
```

**核对**　查操作结果及新片段标识，回读原件和副本。AI 音符可用 create_ai_note、move_ai_note、trim_ai_note、set_ai_note_velocity，位置按工程刻度。

**遇到问题**　复制不符合预期先查目标轨、锚点及编组。不要为了消除错误就自动打开 allowLossy。

[练习 / Try this](../../Prompts/timeline.md#edit_clips)

<a id="undo"></a>

## 15 撤销上一项编辑 · `studio.undo`

仅给当前工程标识和控制编号。先确认历史顶端是哪一次编辑，尤其注意后台任务和人工操作穿插的情况。

```json
{
  "controlId": "K",
  "projectEpoch": "P"
}
```

**核对**　读取回执及新修订号，回到原位置试听。只撤一次，再决定下一步。

**遇到问题**　外部文件不会因工程撤销自动消失。撤错对象先暂停编辑，确认能否重做。

[练习 / Try this](../../Prompts/timeline.md#undo)

<a id="redo"></a>

## 16 重做刚撤销的编辑 · `studio.redo`

确认仍在原工程，且撤销后没有插入新的编辑。重做针对当前历史位置，不能用它指定任意旧操作。

```json
{
  "controlId": "K",
  "projectEpoch": "P"
}
```

**核对**　读取回执，比较重做前后的轨道、片段或音符数量。

**遇到问题**　重做不可用时先看撤销历史，避免用原写入请求盲目重放。

[练习 / Try this](../../Prompts/timeline.md#redo)
