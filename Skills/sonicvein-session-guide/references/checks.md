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

## `studio.get_track_details` · 查轨道连接和实例

先从轨道列表取目标标识。改乐器、插槽或总线前读取一次，记录现有连接和实例。

按轨道类型查看 input、output、instrument 等可用字段。记录实例编号供替换前比对。

某些轨道没有乐器或音频输入。先查类型，切换工程后重新取得标识。

## `studio.get_timeline_summary` · 查看一段时间线

从显示小节号开始，读取 1 至 64 小节。分开查看片段、标记、速度、拍号，不按固定四拍推算。

从 clips、markers、tempos、timeSignatures 各自取 nextCursor。续读分别放入 clipCursor、markerCursor、tempoCursor、meterCursor，并带同一时间范围和原版本。

游标只属于原分组和范围。遇到变拍或编辑后版本失配，回到第一段重新定位。

## `studio.transport` · 定位和试听

locate 指定小节。定位后单独发 play，再发 stop。播放和停止时省略 bar。先查看外部同步状态。

读命令回执，再用 get_status 检查 playing 和 positionQuarters。变拍时用时间线核对小节。

播放头未按预期移动，先核实当前工程和外部走带源。不要用改变速度代替定位。

## `studio.create_track` · 创建指定类型的轨道

request 里指定 role 和 count。音频轨可指定布局，乐器绑定要用本机可用的标识。文件夹成员以 folderMembers 中的 id 指定。

按返回的操作编号查结果，再按类型和名称找到新轨。新建 MIDI 轨后要检查乐器或外部输出。

创建失败先减至一轨，核实轨道类型、布局和绑定。新轨无声先检查发声路径，不要重复建轨。

## `studio.rename_track` · 改名并检查旧名

把刚读出的原名原样放进 expectedName。用 trackId 选择对象，name 填新名。

核对回执后重新读取该轨，确认名称变化且轨道标识没有变。

原名不匹配说明现场有变化。向用户展示当前名字，确认后再决定是否改名。

## `studio.add_marker` · 在指定标记轨插入位置点

从轨道列表选择标记轨。小节与拍号均从 1 起算。例子在第五小节第一拍标记主歌。

在时间线的 markers 中检查轨、名称和位置。需要范围结束点时另在 Studio 中编辑。

检查该小节实际拍数。多条标记轨同名时用轨道标识复查，切勿重复插入。

## `studio.get_selection` · 读取当前选择

按 tracks、clips、time 或 piano_notes 分开读取。批量修改前先读轨道，再读片段，最后确认时间范围。

记录选中对象和焦点。响应提供分页游标时原样作为 cursor 续读，并保持相同 scope 和版本。

鼠标改变选择后原游标可能过期。重新读取，不能凭之前选中的轨道推断当前音符。

## `studio.set_selection` · 替换指定范围的选择

轨道用 trackIds，可给 anchorId 和 focusId。片段用 clipIds，可区分 explicitIds 与 followGroups。时间用起止纳秒和 sourceTrackIds，清空用 clear 为 true。

在同一 scope 回读。卷帘用 activeClipId 加 domain，区分 midi、ai、occurrences 和 clear。循环出现项采用读回的完整定位信息。

若焦点轨不在所选范围，重新确定成员。切换活动片段后不要重用先前的音符列表。

## `studio.edit_clips` · 移动、复制、拆分和调整片段

move 或 copy 以锚片段确定新起点。resize 给边和时间差，split 给起止时间，create 给目标轨和起止时间。跨类型复制先评估信息丢失。

查操作结果及新片段标识，回读原件和副本。AI 音符可用 create_ai_note、move_ai_note、trim_ai_note、set_ai_note_velocity，位置按工程刻度。

复制不符合预期先查目标轨、锚点及编组。不要为了消除错误就自动打开 allowLossy。

## `studio.undo` · 撤销上一项编辑

仅给当前工程标识和控制编号。先确认历史顶端是哪一次编辑，尤其注意后台任务和人工操作穿插的情况。

读取回执及新修订号，回到原位置试听。只撤一次，再决定下一步。

外部文件不会因工程撤销自动消失。撤错对象先暂停编辑，确认能否重做。

## `studio.redo` · 重做刚撤销的编辑

确认仍在原工程，且撤销后没有插入新的编辑。重做针对当前历史位置，不能用它指定任意旧操作。

读取回执，比较重做前后的轨道、片段或音符数量。

重做不可用时先看撤销历史，避免用原写入请求盲目重放。

## `studio.get_operation_status` · 查询任务和分段结果

轮询同一工程里的操作。先读 state，再按结果种类取实体、传输明细、分析或生成页。取生成音频时另发只含公共字段、操作号和三个音频参数的请求。

记录 cancellable 和终态。音频请求用 audioClipIndex、audioFirstFrame、audioFrames，单次取 1 到 8192 帧，按实得帧数前进。

编号不属于当前工程时停止轮询。失败先读错误，超时保留原编号，不要重新提交写操作。

## `studio.cancel_operation` · 请求取消进行中的任务

先确认操作对应本次导入或渲染，状态允许取消。提交一次并继续查询，期间不要移动源文件。

cancellationRequested 表示已请求。等 cancelled、failed 或 succeeded，再核查已落地的工程内容与文件。

任务可能先一步成功。若不可取消，等结果后决定是否撤销或保留，不要连发停止。

## `studio.get_render_status` · 核验渲染结果与警告

传最初收到的操作号。先等终态，分别推进产物、候选、警告的偏移，不把某一页长度当总文件数。

保存实际名称、产物索引与生命周期。需要分析某个结果时，将操作号和对应索引一起交给分析或波形工具。

任务已完成仍找不到文件时查最终名称、生命周期和写出位置。保留警告，避免盲目覆盖。
