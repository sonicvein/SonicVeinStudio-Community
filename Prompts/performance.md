# AI 人声与乐器 / Performance

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="set_voice_library"></a>

## 44 绑定或清除音色库 · 修改

```text
把主唱 AI 轨绑定到我已选择的本机歌声库。找不到就停。
```

```text
Bind the chosen local voice library to the lead AI track. Stop if missing.
```

核对安装目录给出的具体选择与当前绑定，别替换成同名的另一套。

[`studio.set_voice_library` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#set_voice_library)

<a id="set_lyrics"></a>

## 45 预览、分配或清空歌词 · 读写

```text
把“潮水来信”分给已确认的四个音，先预览分配，不提交。
```

```text
Preview assigning 清风 to these two notes without submitting.
```

检查字与音符一一对应，预览后再决定是否写入，特别留意延音。

[`studio.set_lyrics` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#set_lyrics)

<a id="edit_phonemes"></a>

## 46 校对单音的发音和时长 · 读写

```text
仅预览“行走”中“行”的读音修正，保留歌词文本。
```

```text
Preview correcting the first syllable in 行走. Keep lyric text.
```

依据音源和语言支持的音素，先查目标字和对应音，不把普通拼音直接当作音素编码。

[`studio.edit_phonemes` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#edit_phonemes)

<a id="edit_pitch_curve"></a>

## 47 替换或清除单音音高曲线 · 修改

```text
只处理已确认的这个长音。先给我音符内的时间点和目标频率，等我同意再替换。
```

```text
Plan a pitch curve for this note with local ticks and Hz. Wait before replacing.
```

音符内部用 tick，音高用 Hz。先确认替换范围，别把 MIDI 音符号当成频率。

[`studio.edit_pitch_curve` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#edit_pitch_curve)

<a id="edit_vocal_expression"></a>

## 48 调整人声表情曲线 · 修改

```text
为主唱句尾设计一条可用的表现参数曲线，先列参数范围和起止点。
```

```text
List supported expression ranges and propose a phrase-end curve without applying.
```

按人声片段源内的时间和参数原生单位计算。参数不支持时停下，不改轨道推子。

[`studio.edit_vocal_expression` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#edit_vocal_expression)

<a id="set_instrument_articulation"></a>

## 49 向乐器音符分配技法 · 修改

```text
仅将指定循环轮次里的两个弦乐音改用已确认的短弓技法。
```

```text
Set the confirmed short bow on these two notes in just this loop occurrence.
```

核对轮次、音符和技法键。空键列表会清掉相关技法及音高过渡指令。

[`studio.set_instrument_articulation` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#set_instrument_articulation)

<a id="render_ai_voice"></a>

## 50 生成一段人声 · 生成

```text
生成主唱轨与指定两小节相交的 AI 人声片段，先列出会涉及的完整片段。
```

```text
List the full AI vocal clips intersecting these bars before generation.
```

按活动播放列表取相交片段，生成以整段为单位。查任务并试听字头和句尾。

[`studio.render_ai_voice` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#render_ai_voice)

<a id="render_ai_instrument"></a>

## 51 生成一段 AI 乐器演奏 · 生成

```text
生成弦乐轨与指定副歌范围相交的 AI 乐器片段。
```

```text
Generate the AI string clips intersecting the confirmed chorus.
```

核对完整片段范围和技法。生成后复听换弓点，完成生成不等于已导出混音文件。

[`studio.render_ai_instrument` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/performance.md#render_ai_instrument)
