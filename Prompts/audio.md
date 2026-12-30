# 导入、分析与电平 / Audio

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="import_midi"></a>

## 32 导入标准 MIDI 文件 · 导入

```text
把我刚授权的钢琴 MIDI 导入练习副本，先告诉我时间图会怎样处理。
```

```text
Explain timeline options before importing my authorized piano MIDI into the practice copy.
```

先明确文件、目标和时间图选项。等导入任务结束，再核对小节线与片段。

[`studio.import_midi` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/audio.md#import_midi)

<a id="import_audio"></a>

## 33 把音频加入工程或素材池 · 导入

```text
把我选好的两条军鼓录音复制进练习工程，从同一起点放置。
```

```text
Copy the two authorized snare recordings into the practice copy at a common start.
```

核对文件授权、复制或引用方式和声道策略。需要转换时可能生成副本。

[`studio.import_audio` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/audio.md#import_audio)

<a id="analyze_audio"></a>

## 34 提交音频测量 · 分析

```text
分析选定片段的原始媒体，报告可用的电平和频谱信息。
```

```text
Analyze the selected original media and report available levels and spectrum.
```

说清测的是原媒体、处理后片段还是渲染产物。查分析任务，不能把未加门限的 K 加权估计写成标准 LUFS。

[`studio.analyze_audio` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/audio.md#analyze_audio)

<a id="get_waveform"></a>

## 35 按时间取波形峰值 · 读取

```text
查看指定鼓片段第一声道开头一秒的波形，标出未准备好的部分。
```

```text
Inspect the first second of channel one on the drum clip and flag unavailable bins.
```

按通道和时间窗口读取，最多 2048 格。近似、等待和无数据各有含义。渲染产物需查操作结果。

[`studio.get_waveform` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/audio.md#get_waveform)

<a id="get_metering"></a>

## 36 读取一次轨道电平快照 · 读取

```text
查看当前主唱轨的表头，有没有保持中的削波提示？
```

```text
Check the vocal meter for held clipping indicators.
```

可观察轨道或 VCA。区分无数据和静音，峰值保持可能来自较早的音频块。

[`studio.get_metering` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/audio.md#get_metering)
