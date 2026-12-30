# 军鼓的两个起音 / Audio inspector

Compare two authorized recordings at a common start. Keep the natural timing between microphones.

[返回实战目录](README.md) · [查看 Skill](../../Skills/sonicvein-audio-inspector/SKILL.md)

使用自己有权使用的两条同步录音，如 SnareTop 与 Room。截取同一段，保留起点。先降低监听音量。

## 第 1 步

```text
只将已授权的两条录音复制到练习工程的两条独立轨，从工程起点对齐，不做归一化或时间校正。完成后列出创建的片段。
```

**核对**　等导入任务完成。检查工程起点、文件声道、片段数。两条录音的第一个非零采样不一定同时到达。已有片段时跳过导入。

## 第 2 步

```text
比较两个片段第一声道开头一秒，各取 256 列波形。报告首个明显起音的大致范围、空列和未就绪列，不移动音频。
```

**核对**　一列约 3.91 ms。缩小到起音附近的 100 ms 再取 256 列，分辨率约 0.39 ms。波形列不能证明采样级延迟，保留自然时差。

## 第 3 步

```text
用同一口径分别分析原始媒体。给出有效读数、单位和缺失项。播放由我控制，请分别读一次两条轨的电平快照。
```

**核对**　先看操作终态，再看分析数据。区分媒体的峰值和播放时的表头，保持峰不代表此刻仍削波。K 加权未门控估计不等同于综合 LUFS。若有异常，先标出复听段，保留位置。

## 相关工具与可选分支 / Tools and optional steps

- [查看一段时间线](../ToolReference/session.md#get_timeline_summary) · [复制提示词 / Prompt](../../Prompts/session.md#get_timeline_summary)
- [读取当前选择](../ToolReference/timeline.md#get_selection) · [复制提示词 / Prompt](../../Prompts/timeline.md#get_selection)
- [查询任务和分段结果](../ToolReference/transactions.md#get_operation_status) · [复制提示词 / Prompt](../../Prompts/transactions.md#get_operation_status)
- [把音频加入工程或素材池](../ToolReference/audio.md#import_audio) · [复制提示词 / Prompt](../../Prompts/audio.md#import_audio)
- [提交音频测量](../ToolReference/audio.md#analyze_audio) · [复制提示词 / Prompt](../../Prompts/audio.md#analyze_audio)
- [按时间取波形峰值](../ToolReference/audio.md#get_waveform) · [复制提示词 / Prompt](../../Prompts/audio.md#get_waveform)
- [读取一次轨道电平快照](../ToolReference/audio.md#get_metering) · [复制提示词 / Prompt](../../Prompts/audio.md#get_metering)
