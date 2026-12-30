# AI 人声与乐器 / Performance

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/performance.md)

<a id="set_voice_library"></a>

## 44 绑定或清除音色库 · `studio.set_voice_library`

从目标安装中核实包摘要、乐器标识、版本和工厂预设，set 时四项一起传。clear 时只保留轨、动作和公共字段。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "action": "set",
  "trackId": "T",
  "packageDigest": "D",
  "instrumentId": "I",
  "instrumentVersion": "V",
  "factoryPresetId": "F"
}
```

**核对**　等待任务完成，检查轨道的模型绑定及可用状态。确认语言、音素集和技法与目标一致后再输入。

**遇到问题**　同名音色也可能来自不同版本。缺失时先恢复相应安装，避免用显示名称猜标识。

[练习 / Try this](../../Prompts/performance.md#set_voice_library)

<a id="set_lyrics"></a>

## 45 预览、分配或清空歌词 · `studio.set_lyrics`

explicit 按音符列表顺序分配，consecutive 只给起音，按需传 startingCycle。先 preview，再用 page 查后续分配。清词改用 clear 模式。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "action": "preview",
  "clipId": "C",
  "mode": "assign",
  "targetMode": "explicit",
  "notes": [
    "N1",
    "N2"
  ],
  "text": "清风",
  "language": "zh",
  "phonemeSet": "S"
}
```

**核对**　查看 requiredNotes、分配和诊断。多音字可带 selectedPinyin。确认后以 submit 重送编辑内容，按任务号跟踪。用 release 释放观测。

**遇到问题**　遇到覆盖要求先展示原词和新词，获得确认才传 overwriteConfirmed。音符不足时缩短文字或重选范围。

[练习 / Try this](../../Prompts/performance.md#set_lyrics)

<a id="edit_phonemes"></a>

## 46 校对单音的发音和时长 · `studio.edit_phonemes`

选一个音符，按发音顺序提供音素。时值可省略，指定时 startTick 和 endTick 要成对。先 preview，用 page 核对，再 submit 同一编辑。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "action": "preview",
  "clipId": "C",
  "notes": [
    "N1"
  ],
  "language": "zh",
  "phonemeSet": "S",
  "phonemes": [
    {
      "symbol": "a",
      "startTick": 0,
      "endTick": 120
    }
  ]
}
```

**核对**　听辅音进入和元音尾部，确认与下一个字的衔接。完成后按 observationId 释放预览。

**遇到问题**　符号无效时查当前音库的音素集。边界不合法时先去掉手填时间验证符号，再逐段加回。

[练习 / Try this](../../Prompts/performance.md#edit_phonemes)

<a id="edit_pitch_curve"></a>

## 47 替换或清除单音音高曲线 · `studio.edit_pitch_curve`

音高值用 Hz，例中由 440 Hz 到 442 Hz。按模型定义确定命名空间、符号、参数支持范围及版本。replace 提供按时序排列的点，shape 可用 linear 或 step。仅改某次出现用 placement 和 cycle。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "action": "replace",
  "trackId": "T",
  "clipId": "C",
  "noteId": "N",
  "namespaceId": "NS",
  "symbolId": "Pitch",
  "scope": "definition",
  "shape": "linear",
  "points": [
    {
      "tick": 0,
      "value": 440
    },
    {
      "tick": 120,
      "value": 442
    }
  ]
}
```

**核对**　等待提交结果，比较目标音和循环中下一次出现，核对音头、过渡和结尾。

**遇到问题**　clear 只传递增的 beginTick、endTick 作为范围，不带点和形状。cycle 为源 tick 偏移，不能直接填循环序号。

[练习 / Try this](../../Prompts/performance.md#edit_pitch_curve)

<a id="edit_vocal_expression"></a>

## 48 调整人声表情曲线 · `studio.edit_vocal_expression`

按片段编辑模型支持的表情，不传单音 noteId。先确认 symbolId 对应的参数、值域和时基。范围清除用 clear 和起止 tick。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "action": "replace",
  "trackId": "T",
  "clipId": "C",
  "namespaceId": "NS",
  "symbolId": "Dynamics",
  "shape": "linear",
  "points": [
    {
      "tick": 0,
      "value": 0.4
    },
    {
      "tick": 240,
      "value": 0.6
    }
  ]
}
```

**核对**　等待操作完成后检查目标层，分别试听修改段及其前后一个字。必要时重新生成人声。

**遇到问题**　看不到变化时检查是否写到了另一层或循环位置。不要假设所有模型都使用相同的单位。

[练习 / Try this](../../Prompts/performance.md#edit_vocal_expression)

<a id="set_instrument_articulation"></a>

## 49 向乐器音符分配技法 · `studio.set_instrument_articulation`

对照当前 AI 乐器可用的技法键，把同一组 keys 分配给指定音符。限制某次循环时再给 cycle。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "clipId": "C",
  "notes": [
    "N1",
    "N2"
  ],
  "keys": [
    "short"
  ]
}
```

**核对**　按操作号核对结果。比较所选两音和紧随其后的未选音，听断连和发音长度。

**遇到问题**　键不被接受时检查模型、版本和音符归属。键值要取自实际定义，不能直接传中文行名。

[练习 / Try this](../../Prompts/performance.md#set_instrument_articulation)

<a id="render_ai_voice"></a>

## 50 生成一段人声 · `studio.render_ai_voice`

确认音色绑定、歌词和发音均已提交。选包含完整字头字尾的四秒，先做短段。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "firstNanosecond": 0,
  "lastNanosecond": 4000000000
}
```

**核对**　轮询操作的生成结果，检查段数和诊断。成功后比较咬字、音准与伴奏位置，再决定是否扩大范围。

**遇到问题**　无输出时查轨道角色、模型和区间内音符。不要把人声生成结果当成总线交付文件。

[练习 / Try this](../../Prompts/performance.md#render_ai_voice)

<a id="render_ai_instrument"></a>

## 51 生成一段 AI 乐器演奏 · `studio.render_ai_instrument`

选择已绑定模型的 AI 乐器轨。区间从 1 秒到 5 秒，覆盖技法变化并留出音尾。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "firstNanosecond": 1000000000,
  "lastNanosecond": 5000000000
}
```

**核对**　看生成任务各段的结果，在时间线上试听发音、力度与衔接。交付仍需另做混音或分轨导出。

**遇到问题**　无声先查轨道类型、音域和音符位置。若技法不对，回查 keys 和作用范围后再生成。

[练习 / Try this](../../Prompts/performance.md#render_ai_instrument)
