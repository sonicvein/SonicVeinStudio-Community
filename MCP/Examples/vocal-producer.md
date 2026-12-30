# 两个音上的“清风” / Voice and instrumentation

Preview two syllables, correct a single onset and compare a bowed response without changing later loops.

[返回实战目录](README.md) · [查看 Skill](../../Skills/sonicvein-vocal-producer/SKILL.md)

自备可用的 AI 人声和弦乐音库。在人声轨准备两个不重叠的音，第二个音为 A4 且长度超过 120 tick。在弦乐轨准备两个应答音。若没有可用音库，只做计划。

## 第 1 步

```text
核对主唱轨绑定的安装包和版本。只预览将“清风”按顺序分给这两个音，列出分配、音素和覆盖风险。缺标识就停。
```

**核对**　按实际音库选音素集。原音色不正确时先由操作者确认替换和预设。预览应分别落在“清”和“风”。音符不足、需要覆盖或读音有歧义都先处理。使用预览后释放观测。

## 第 2 步

```text
我已核对分字。提交同一份歌词，只预览第二个字的辅音边界调整。给我看第二音从 440 Hz 到 442 Hz 的前 120 tick 方案，并列出句尾表情曲线作用范围。先不改曲线。
```

**核对**　用单音内的 tick 标示音高，用片段源的时间标示表情。只在确认后做替换，比较本次与下一轮。若音素不被接受，恢复库的默认发音再核对。勿直接把拼音写成音素符号。

## 第 3 步

```text
弦乐只改本次应答两音，使用音库实际提供的短弓键。列出与练习区间相交的整个人声和乐器片段，等我确认后分别生成。
```

**核对**　不要把空键当短弓。按各自操作号核对完成情况。复听人声字头、尾音和弓法变化，连带检查下一个未选音。漏音时先查活动播放列表和片段归属，再修音符。

## 相关工具与可选分支 / Tools and optional steps

- [移动、复制、拆分和调整片段](../ToolReference/timeline.md#edit_clips) · [复制提示词 / Prompt](../../Prompts/timeline.md#edit_clips)
- [查询任务和分段结果](../ToolReference/transactions.md#get_operation_status) · [复制提示词 / Prompt](../../Prompts/transactions.md#get_operation_status)
- [绑定或清除音色库](../ToolReference/performance.md#set_voice_library) · [复制提示词 / Prompt](../../Prompts/performance.md#set_voice_library)
- [预览、分配或清空歌词](../ToolReference/performance.md#set_lyrics) · [复制提示词 / Prompt](../../Prompts/performance.md#set_lyrics)
- [校对单音的发音和时长](../ToolReference/performance.md#edit_phonemes) · [复制提示词 / Prompt](../../Prompts/performance.md#edit_phonemes)
- [替换或清除单音音高曲线](../ToolReference/performance.md#edit_pitch_curve) · [复制提示词 / Prompt](../../Prompts/performance.md#edit_pitch_curve)
- [调整人声表情曲线](../ToolReference/performance.md#edit_vocal_expression) · [复制提示词 / Prompt](../../Prompts/performance.md#edit_vocal_expression)
- [向乐器音符分配技法](../ToolReference/performance.md#set_instrument_articulation) · [复制提示词 / Prompt](../../Prompts/performance.md#set_instrument_articulation)
- [生成一段人声](../ToolReference/performance.md#render_ai_voice) · [复制提示词 / Prompt](../../Prompts/performance.md#render_ai_voice)
- [生成一段 AI 乐器演奏](../ToolReference/performance.md#render_ai_instrument) · [复制提示词 / Prompt](../../Prompts/performance.md#render_ai_instrument)
