# 工具参考 / Tool reference

[返回 MCP 专区 / Hub](../) · [提示词 / Prompts](../../Prompts/) · [输入定义 / Schemas](schemas.json) · [参数示例 / Arguments](arguments.json)

每个 JSON 代码框只示范一个 `arguments` 分支，与提示词是两项独立练习。先用 `tools/list` 获取当前定义。一次调用只选一个合法分支，省略不适用的字段。用 `tools/call` 的 `params.name` 指定工具全名，`params.arguments` 放参数对象。用实时标识替换示例中的 K（控制）、P（工程）、7（修订）、T（轨）、C（片段）、O（操作）及其他 ID、索引、路径。编号与值都不能跨工程套用。

Each JSON block shows one independent argument example, not a script or a translation of the prompt. Use the live tool schema. Substitute current IDs, revisions, observations, granted paths, times and device values. Check task completion and read back before continuing.


## [接管、只读检查和走带 / Session](session.md)

- 01 [申请独占控制 · `studio.begin_control`](session.md#begin_control)
- 02 [延长本次控制 · `studio.keep_control_alive`](session.md#keep_control_alive)
- 03 [主动交回控制 · `studio.end_control`](session.md#end_control)
- 04 [读当前工程和走带 · `studio.get_status`](session.md#get_status)
- 05 [按页找轨道 · `studio.list_tracks`](session.md#list_tracks)
- 06 [查轨道连接和实例 · `studio.get_track_details`](session.md#get_track_details)
- 07 [查看一段时间线 · `studio.get_timeline_summary`](session.md#get_timeline_summary)
- 08 [定位和试听 · `studio.transport`](session.md#transport)

## [轨道、标记与选择 / Timeline](timeline.md)

- 09 [创建指定类型的轨道 · `studio.create_track`](timeline.md#create_track)
- 10 [改名并检查旧名 · `studio.rename_track`](timeline.md#rename_track)
- 11 [在指定标记轨插入位置点 · `studio.add_marker`](timeline.md#add_marker)
- 12 [读取当前选择 · `studio.get_selection`](timeline.md#get_selection)
- 13 [替换指定范围的选择 · `studio.set_selection`](timeline.md#set_selection)
- 14 [移动、复制、拆分和调整片段 · `studio.edit_clips`](timeline.md#edit_clips)
- 15 [撤销上一项编辑 · `studio.undo`](timeline.md#undo)
- 16 [重做刚撤销的编辑 · `studio.redo`](timeline.md#redo)

## [MIDI、速度与拍号 / MIDI](midi.md)

- 17 [确定 MIDI 片段边界 · `studio.create_midi_clip`](midi.md#create_midi_clip)
- 18 [按源区间读取音符 · `studio.list_midi_notes`](midi.md#list_midi_notes)
- 19 [写入或更改音符 · `studio.edit_midi_notes`](midi.md#edit_midi_notes)
- 20 [查控制器曲线 · `studio.list_midi_cc`](midi.md#list_midi_cc)
- 21 [增删控制器点 · `studio.edit_midi_cc`](midi.md#edit_midi_cc)
- 22 [设置工程速度 · `studio.set_tempo`](midi.md#set_tempo)
- 23 [修改速度事件 · `studio.edit_tempo_map`](midi.md#edit_tempo_map)
- 24 [写入变拍 · `studio.edit_time_signatures`](midi.md#edit_time_signatures)

## [批量编辑与任务跟踪 / Transactions](transactions.md)

- 25 [打开一份编辑草稿 · `studio.begin_transaction`](transactions.md#begin_transaction)
- 26 [追加步骤或直接提交 · `studio.apply_edits`](transactions.md#apply_edits)
- 27 [预检草稿影响 · `studio.validate_edits`](transactions.md#validate_edits)
- 28 [提交已核对的草稿 · `studio.commit_transaction`](transactions.md#commit_transaction)
- 29 [放弃未提交的草稿 · `studio.rollback_transaction`](transactions.md#rollback_transaction)
- 30 [查询任务和分段结果 · `studio.get_operation_status`](transactions.md#get_operation_status)
- 31 [请求取消进行中的任务 · `studio.cancel_operation`](transactions.md#cancel_operation)

## [导入、分析与电平 / Audio](audio.md)

- 32 [导入标准 MIDI 文件 · `studio.import_midi`](audio.md#import_midi)
- 33 [把音频加入工程或素材池 · `studio.import_audio`](audio.md#import_audio)
- 34 [提交音频测量 · `studio.analyze_audio`](audio.md#analyze_audio)
- 35 [按时间取波形峰值 · `studio.get_waveform`](audio.md#get_waveform)
- 36 [读取一次轨道电平快照 · `studio.get_metering`](audio.md#get_metering)

## [插件、混音与自动化 / Mix](mix.md)

- 37 [按页浏览可用插件 · `studio.list_plugins`](mix.md#list_plugins)
- 38 [装入或替换乐器 · `studio.load_instrument`](mix.md#load_instrument)
- 39 [在指定槽装入效果器 · `studio.insert_effect`](mix.md#insert_effect)
- 40 [读取实例参数快照 · `studio.list_plugin_parameters`](mix.md#list_plugin_parameters)
- 41 [写入一组归一化参数 · `studio.set_plugin_parameters`](mix.md#set_plugin_parameters)
- 42 [改变推子、声像或开关 · `studio.set_track_mix`](mix.md#set_track_mix)
- 43 [观察并编辑自动化曲线 · `studio.edit_automation`](mix.md#edit_automation)

## [AI 人声与乐器 / Performance](performance.md)

- 44 [绑定或清除音色库 · `studio.set_voice_library`](performance.md#set_voice_library)
- 45 [预览、分配或清空歌词 · `studio.set_lyrics`](performance.md#set_lyrics)
- 46 [校对单音的发音和时长 · `studio.edit_phonemes`](performance.md#edit_phonemes)
- 47 [替换或清除单音音高曲线 · `studio.edit_pitch_curve`](performance.md#edit_pitch_curve)
- 48 [调整人声表情曲线 · `studio.edit_vocal_expression`](performance.md#edit_vocal_expression)
- 49 [向乐器音符分配技法 · `studio.set_instrument_articulation`](performance.md#set_instrument_articulation)
- 50 [生成一段人声 · `studio.render_ai_voice`](performance.md#render_ai_voice)
- 51 [生成一段 AI 乐器演奏 · `studio.render_ai_instrument`](performance.md#render_ai_instrument)

## [试听与文件交付 / Delivery](delivery.md)

- 52 [把总线写为正式混音 · `studio.render_audio`](delivery.md#render_audio)
- 53 [生成限时试听片段 · `studio.render_preview`](delivery.md#render_preview)
- 54 [按轨输出一组文件 · `studio.render_stems`](delivery.md#render_stems)
- 55 [核验渲染结果与警告 · `studio.get_render_status`](delivery.md#get_render_status)
