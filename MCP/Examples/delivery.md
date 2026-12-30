# 从 20 秒小样到三条分轨 / Delivery

Preview, confirm, export and reconcile a master plus three stems. On timeout check the original job.

[返回实战目录](README.md) · [查看 Skill](../../Skills/sonicvein-delivery/SKILL.md)

使用至少 20 秒的练习工程，指定唯一主总线和三条要交付的轨道。只授权一个空的输出目录。先约定共同范围、尾音和重名策略。

## 第 1 步

```text
从主总线导出开头 20 秒的临时 WAV，48 kHz，保留 600 秒。先告诉我选的是哪条总线，若有歧义先停。
```

**核对**　确认预览范围是 0 到 20 000 000 000 纳秒。使用实际返回的文件，在有效期内听首拍和结尾。要中止时只对指定且可取消的操作请求取消，再查终态和已写出的部分。

## 第 2 步

```text
小样已确认。把完整约定范围导成 Mix_01，48 kHz、24 位 WAV。另按同一区间导出 Kick、Snare、Overhead 三条分轨，尾音最多延长 3 秒，重名保留两份。
```

**核对**　总线混音和分轨分别保留操作号。按产物、候选和警告独立翻页。目标是一份正式混音加三条分轨，临时文件不算。若有跳过项，记录实际数量。

## 第 3 步

```text
若连接超时，只查前面两个任务，不重导。按实际文件名列出已交付、未完成和警告。用混音产物索引检查开头波形与分析结果。
```

**核对**　任务仍运行时只报告已知进度。没有操作号就核对本机目录和客户端历史。将文件拖到空工程同一起点，复听开头、中段和尾响。共享返回可能让分轨叠加与总混不同，先查路由。

## 相关工具与可选分支 / Tools and optional steps

- [查询任务和分段结果](../ToolReference/transactions.md#get_operation_status) · [复制提示词 / Prompt](../../Prompts/transactions.md#get_operation_status)
- [请求取消进行中的任务](../ToolReference/transactions.md#cancel_operation) · [复制提示词 / Prompt](../../Prompts/transactions.md#cancel_operation)
- [提交音频测量](../ToolReference/audio.md#analyze_audio) · [复制提示词 / Prompt](../../Prompts/audio.md#analyze_audio)
- [按时间取波形峰值](../ToolReference/audio.md#get_waveform) · [复制提示词 / Prompt](../../Prompts/audio.md#get_waveform)
- [把总线写为正式混音](../ToolReference/delivery.md#render_audio) · [复制提示词 / Prompt](../../Prompts/delivery.md#render_audio)
- [生成限时试听片段](../ToolReference/delivery.md#render_preview) · [复制提示词 / Prompt](../../Prompts/delivery.md#render_preview)
- [按轨输出一组文件](../ToolReference/delivery.md#render_stems) · [复制提示词 / Prompt](../../Prompts/delivery.md#render_stems)
- [核验渲染结果与警告](../ToolReference/delivery.md#get_render_status) · [复制提示词 / Prompt](../../Prompts/delivery.md#get_render_status)
