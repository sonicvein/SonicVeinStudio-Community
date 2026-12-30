# 四小节钢琴动机 / MIDI arranger

Stage a track and clip, validate before committing, then verify the notes by reading them back.

[返回实战目录](README.md) · [查看 Skill](../../Skills/sonicvein-arranger/SKILL.md)

打开空白副本，确认第 1 到 5 小节都是 4/4。无需音源。下列四音以 MIDI 编号表示，避免八度叫法不同。

## 第 1 步

```text
只做事务预检。新建一条乐器轨“钢琴草稿”，在该轨从 1.1 到 5.1 建空 MIDI 片段。告诉我影响对象和警告，不提交。
```

**核对**　预期只新增一轨一片段。步骤 2 用 {"step":1,"index":0} 引用步骤 1 的第一个结果。要求带事务号追加。若受影响对象不符就丢弃草稿。预检期间轨道不应出现。

## 第 2 步

```text
只提交刚才通过预检的草稿一次，等任务完成。确认片段独立且为空后，在第一小节每拍写一个四分音符，音高 62、66、69、64，力度 72、78、84、70。其余三小节留空。
```

**核对**　在无偏移的新源上，起点依次为 0、960、1920、2880 源 tick。逐项回读音符，再查 CC64。若没有踏板事件，可在练习副本第一拍写 127，第四拍末前写 0。重读同一通道，辨别粘连。

## 第 3 步

```text
另存变拍练习。若播放头在工程起点，把起始速度设为 100 BPM，第 9 小节改为 104 BPM。第 9 至 12 小节用 3/4，第 13 小节恢复 4/4。先说明位置再等我确认。
```

**核对**　在原先全为 4/4 的例子里，新恢复点距变拍点 12 个四分音符。不要按原 16 拍落点写。替代练习可导入自备钢琴 MIDI 并保留当前时间图。若直接创建空片段，使用既有空轨，勿对刚创建的范围再建一次。

## 相关工具与可选分支 / Tools and optional steps

- [查看一段时间线](../ToolReference/session.md#get_timeline_summary) · [复制提示词 / Prompt](../../Prompts/session.md#get_timeline_summary)
- [确定 MIDI 片段边界](../ToolReference/midi.md#create_midi_clip) · [复制提示词 / Prompt](../../Prompts/midi.md#create_midi_clip)
- [按源区间读取音符](../ToolReference/midi.md#list_midi_notes) · [复制提示词 / Prompt](../../Prompts/midi.md#list_midi_notes)
- [写入或更改音符](../ToolReference/midi.md#edit_midi_notes) · [复制提示词 / Prompt](../../Prompts/midi.md#edit_midi_notes)
- [查控制器曲线](../ToolReference/midi.md#list_midi_cc) · [复制提示词 / Prompt](../../Prompts/midi.md#list_midi_cc)
- [增删控制器点](../ToolReference/midi.md#edit_midi_cc) · [复制提示词 / Prompt](../../Prompts/midi.md#edit_midi_cc)
- [设置工程速度](../ToolReference/midi.md#set_tempo) · [复制提示词 / Prompt](../../Prompts/midi.md#set_tempo)
- [修改速度事件](../ToolReference/midi.md#edit_tempo_map) · [复制提示词 / Prompt](../../Prompts/midi.md#edit_tempo_map)
- [写入变拍](../ToolReference/midi.md#edit_time_signatures) · [复制提示词 / Prompt](../../Prompts/midi.md#edit_time_signatures)
- [打开一份编辑草稿](../ToolReference/transactions.md#begin_transaction) · [复制提示词 / Prompt](../../Prompts/transactions.md#begin_transaction)
- [追加步骤或直接提交](../ToolReference/transactions.md#apply_edits) · [复制提示词 / Prompt](../../Prompts/transactions.md#apply_edits)
- [预检草稿影响](../ToolReference/transactions.md#validate_edits) · [复制提示词 / Prompt](../../Prompts/transactions.md#validate_edits)
- [提交已核对的草稿](../ToolReference/transactions.md#commit_transaction) · [复制提示词 / Prompt](../../Prompts/transactions.md#commit_transaction)
- [放弃未提交的草稿](../ToolReference/transactions.md#rollback_transaction) · [复制提示词 / Prompt](../../Prompts/transactions.md#rollback_transaction)
- [查询任务和分段结果](../ToolReference/transactions.md#get_operation_status) · [复制提示词 / Prompt](../../Prompts/transactions.md#get_operation_status)
- [请求取消进行中的任务](../ToolReference/transactions.md#cancel_operation) · [复制提示词 / Prompt](../../Prompts/transactions.md#cancel_operation)
- [导入标准 MIDI 文件](../ToolReference/audio.md#import_midi) · [复制提示词 / Prompt](../../Prompts/audio.md#import_midi)
