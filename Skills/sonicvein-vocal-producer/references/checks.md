# 任务核对表 / Tool checks

按需查询。实际参数由本机工具目录决定。

## `studio.begin_control` · 申请独占控制

填写用户能辨认的客户端名称。先完成 MCP 初始化，在等待接管的 Studio 实例上调用一次，不传上次的控制编号。

保存 controlId 和 idleTimeoutSeconds，核对客户端名称及界面状态。再调用 get_status。

显示另一客户端已接管时停止请求。请操作者确认当前会话，避免两个客户端反复争用。

## `studio.keep_control_alive` · 延长本次控制

用户正在看预览、尚未决定是否提交时，在当前连接上及时续期。不要等到第 60 秒才发出。

成功返回 idleTimeoutSeconds。只更新控制期限，工程版本和后台进度仍需分别读取。

过期不能靠下一次心跳恢复。重新取得控制后重新读取工程、选择和任务。

## `studio.end_control` · 主动交回控制

先核对未结束的任务和待处理草稿，确认交接后在原连接调用。不要把它当成停止播放或取消导出。

检查 ended 为 true，在 Studio 确认接管提示已消失。清除客户端保存的本次引用。

未收到答复时先看 Studio 状态。不要继续用旧编号发送下一批编辑。

## `studio.get_status` · 读当前工程和走带

接管、切换工程、修改完成后各读一次。先看 available 和 state，再使用工程标识。

name、unsaved、playing 和 positionQuarters 分别表示工程名、未保存状态、播放状态和四分音符位置。保存同次读取的 projectEpoch 与 revision。

changing 时等待切换完成。no_project 时先在 Studio 中打开工程，unavailable 时停止写入。

## `studio.list_tracks` · 按页找轨道

按零起点偏移读取，每页 1 至 100 条。先按类型和名称筛选，再拿 id 核实同名轨，不能拿行号当标识。

读取 tracks 中的 id、name、type、muted、soloed。用本页实际数量推进 offset，到 total 结束。

各页的工程标识或修订号不同就从第一页重读，避免删轨后错位。

## `studio.get_timeline_summary` · 查看一段时间线

从显示小节号开始，读取 1 至 64 小节。分开查看片段、标记、速度、拍号，不按固定四拍推算。

从 clips、markers、tempos、timeSignatures 各自取 nextCursor。续读分别放入 clipCursor、markerCursor、tempoCursor、meterCursor，并带同一时间范围和原版本。

游标只属于原分组和范围。遇到变拍或编辑后版本失配，回到第一段重新定位。

## `studio.edit_clips` · 移动、复制、拆分和调整片段

move 或 copy 以锚片段确定新起点。resize 给边和时间差，split 给起止时间，create 给目标轨和起止时间。跨类型复制先评估信息丢失。

查操作结果及新片段标识，回读原件和副本。AI 音符可用 create_ai_note、move_ai_note、trim_ai_note、set_ai_note_velocity，位置按工程刻度。

复制不符合预期先查目标轨、锚点及编组。不要为了消除错误就自动打开 allowLossy。

## `studio.get_operation_status` · 查询任务和分段结果

轮询同一工程里的操作。先读 state，再按结果种类取实体、传输明细、分析或生成页。取生成音频时另发只含公共字段、操作号和三个音频参数的请求。

记录 cancellable 和终态。音频请求用 audioClipIndex、audioFirstFrame、audioFrames，单次取 1 到 8192 帧，按实得帧数前进。

编号不属于当前工程时停止轮询。失败先读错误，超时保留原编号，不要重新提交写操作。

## `studio.cancel_operation` · 请求取消进行中的任务

先确认操作对应本次导入或渲染，状态允许取消。提交一次并继续查询，期间不要移动源文件。

cancellationRequested 表示已请求。等 cancelled、failed 或 succeeded，再核查已落地的工程内容与文件。

任务可能先一步成功。若不可取消，等结果后决定是否撤销或保留，不要连发停止。

## `studio.set_voice_library` · 绑定或清除音色库

从目标安装中核实包摘要、乐器标识、版本和工厂预设，set 时四项一起传。clear 时只保留轨、动作和公共字段。

等待任务完成，检查轨道的模型绑定及可用状态。确认语言、音素集和技法与目标一致后再输入。

同名音色也可能来自不同版本。缺失时先恢复相应安装，避免用显示名称猜标识。

## `studio.set_lyrics` · 预览、分配或清空歌词

explicit 按音符列表顺序分配，consecutive 只给起音，按需传 startingCycle。先 preview，再用 page 查后续分配。清词改用 clear 模式。

查看 requiredNotes、分配和诊断。多音字可带 selectedPinyin。确认后以 submit 重送编辑内容，按任务号跟踪。用 release 释放观测。

遇到覆盖要求先展示原词和新词，获得确认才传 overwriteConfirmed。音符不足时缩短文字或重选范围。

## `studio.edit_phonemes` · 校对单音的发音和时长

选一个音符，按发音顺序提供音素。时值可省略，指定时 startTick 和 endTick 要成对。先 preview，用 page 核对，再 submit 同一编辑。

听辅音进入和元音尾部，确认与下一个字的衔接。完成后按 observationId 释放预览。

符号无效时查当前音库的音素集。边界不合法时先去掉手填时间验证符号，再逐段加回。

## `studio.edit_pitch_curve` · 替换或清除单音音高曲线

音高值用 Hz，例中由 440 Hz 到 442 Hz。按模型定义确定命名空间、符号、参数支持范围及版本。replace 提供按时序排列的点，shape 可用 linear 或 step。仅改某次出现用 placement 和 cycle。

等待提交结果，比较目标音和循环中下一次出现，核对音头、过渡和结尾。

clear 只传递增的 beginTick、endTick 作为范围，不带点和形状。cycle 为源 tick 偏移，不能直接填循环序号。

## `studio.edit_vocal_expression` · 调整人声表情曲线

按片段编辑模型支持的表情，不传单音 noteId。先确认 symbolId 对应的参数、值域和时基。范围清除用 clear 和起止 tick。

等待操作完成后检查目标层，分别试听修改段及其前后一个字。必要时重新生成人声。

看不到变化时检查是否写到了另一层或循环位置。不要假设所有模型都使用相同的单位。

## `studio.set_instrument_articulation` · 向乐器音符分配技法

对照当前 AI 乐器可用的技法键，把同一组 keys 分配给指定音符。限制某次循环时再给 cycle。

按操作号核对结果。比较所选两音和紧随其后的未选音，听断连和发音长度。

键不被接受时检查模型、版本和音符归属。键值要取自实际定义，不能直接传中文行名。

## `studio.render_ai_voice` · 生成一段人声

确认音色绑定、歌词和发音均已提交。选包含完整字头字尾的四秒，先做短段。

轮询操作的生成结果，检查段数和诊断。成功后比较咬字、音准与伴奏位置，再决定是否扩大范围。

无输出时查轨道角色、模型和区间内音符。不要把人声生成结果当成总线交付文件。

## `studio.render_ai_instrument` · 生成一段 AI 乐器演奏

选择已绑定模型的 AI 乐器轨。区间从 1 秒到 5 秒，覆盖技法变化并留出音尾。

看生成任务各段的结果，在时间线上试听发音、力度与衔接。交付仍需另做混音或分轨导出。

无声先查轨道类型、音域和音符位置。若技法不对，回查 keys 和作用范围后再生成。

## `studio.get_render_status` · 核验渲染结果与警告

传最初收到的操作号。先等终态，分别推进产物、候选、警告的偏移，不把某一页长度当总文件数。

保存实际名称、产物索引与生命周期。需要分析某个结果时，将操作号和对应索引一起交给分析或波形工具。

任务已完成仍找不到文件时查最终名称、生命周期和写出位置。保留警告，避免盲目覆盖。
