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

## `studio.create_track` · 创建指定类型的轨道

request 里指定 role 和 count。音频轨可指定布局，乐器绑定要用本机可用的标识。文件夹成员以 folderMembers 中的 id 指定。

按返回的操作编号查结果，再按类型和名称找到新轨。新建 MIDI 轨后要检查乐器或外部输出。

创建失败先减至一轨，核实轨道类型、布局和绑定。新轨无声先检查发声路径，不要重复建轨。

## `studio.edit_clips` · 移动、复制、拆分和调整片段

move 或 copy 以锚片段确定新起点。resize 给边和时间差，split 给起止时间，create 给目标轨和起止时间。跨类型复制先评估信息丢失。

查操作结果及新片段标识，回读原件和副本。AI 音符可用 create_ai_note、move_ai_note、trim_ai_note、set_ai_note_velocity，位置按工程刻度。

复制不符合预期先查目标轨、锚点及编组。不要为了消除错误就自动打开 allowLossy。

## `studio.create_midi_clip` · 确定 MIDI 片段边界

先核实目标为可接收 MIDI 的轨道。起止为工程刻度，末端大于起点。例中的长度只表示刻度差。

检查回执中的实体标识。用时间线读回起点与范围，之后把片段标识传给音符工具。

不要用毫秒直接填刻度。创建后无声先看是否已写入音符并分配乐器。

## `studio.list_midi_notes` · 按源区间读取音符

指定片段和源刻度区间，按页读音符。先确认片段的可见起点、循环和移调，再对照卷帘。

从 notes 保存音符 id、起点、时长、音高和力度等。hasMore 为真时推进 offset，每页最多 100 条。

空页先核对源坐标、裁剪与偏移，不要把循环重复听到的每一遍都当成独立音符。

## `studio.edit_midi_notes` · 写入或更改音符

add 写全音符属性。update 还要带原 id 并保留未改字段。remove 只给 kind 和 id。通道用 0 至 15，音高与两种力度用 0 至 127。

检查回执和实体标识，再读回同段 notes。示例写入一个非静音音符，试听前核实输出。

时长至少一个刻度。共享素材先检查其他放置位置，避免一次修改影响多个乐句。

## `studio.list_midi_cc` · 查控制器曲线

controller 是控制器号。先分开查调制与踏板，再按源刻度和通道匹配目标。

从 points 记录身份、位置、数值与形状。按 hasMore 翻页，保留原对象身份供编辑。

没有点先查控制器编号和源区间。轨道插件自动化要另读参数曲线。

## `studio.edit_midi_cc` · 增删控制器点

add 给通道、源刻度和 0 至 127 的值。update 再带 identity，内含 kind 和 id。remove 只带动作和身份。

回读控制器，在目标位置前后试听。线性过渡要与下一点一起检查。

区分 point 和 event 身份。踏板开关优先检查阶梯变化，错误斜坡会改变跨越阈值的位置。

## `studio.set_tempo` · 设置工程速度

输入每分钟拍数，允许 20 至 360。先记下原速度和已有速度事件，局部变化使用速度图工具。

收到回执后核对时间线和走带显示，比较同一小节的实际时长。

工程已有复杂速度图时不要反复写总速度。先读指定小节的事件再决定。

## `studio.edit_tempo_map` · 修改速度事件

在指定工程刻度写入速度。要改指定事件可带 target.id，移除用 remove 加 target.id。

查询操作结果，重新读该范围的 tempos，比较前后事件的位置和速度。

目标已被其他编辑替换时重取事件编号。录音对齐工程先在副本试改。

## `studio.edit_time_signatures` · 写入变拍

用工程刻度、分子和分母写入拍号。修改指定项带 target.id，删除用 remove 和目标编号。

查操作结果，再从 timeSignatures 读回。核对后面两个小节的第一拍及标记落点。

示例刻度不保证在你的工程是小节首拍。先按当前节拍定位，再检查分母和相邻事件。

## `studio.begin_transaction` · 打开一份编辑草稿

用刚读到的工程和修订建立草稿。先记录基线轨数与选区，再把需要一起确认的步骤放进同一份草稿。

保存整数 transactionId。此时不应在时间线上寻找新轨，下一步用 apply_edits 追加。

切换工程后放弃原方案，从新工程重新选目标。不要把草稿编号当操作编号查询。

## `studio.apply_edits` · 追加步骤或直接提交

示例的第二步取第一步新建的第一个对象。步骤编号在草稿中应唯一。带 transactionId 时追加。直接执行时移除它并传工程与修订，不能同时传两套定位字段。

```json
{
  "controlId": "K",
  "transactionId": 5,
  "steps": [
    {
      "id": 1,
      "kind": "create_tracks",
      "role": "midi",
      "count": 1,
      "name": "Intro"
    },
    {
      "id": 2,
      "kind": "create_midi_clip",
      "track": {
        "step": 1,
        "index": 0
      },
      "startTick": 0,
      "endTick": 1920
    }
  ]
}
```

草稿返回 appended 与原编号，接着验证。直接提交返回受理状态和 operationId，要等终态。

检查引用是否指向前面的产物、索引是否越界。直接执行超时先查实际轨数，避免重建一次。

## `studio.validate_edits` · 预检草稿影响

提交前检查所有步骤。分页沿用 observationId，分别推进 diagnosticOffset 与 impactOffset，避免把影响列表误当错误数。

阅读 valid、诊断和受影响对象。即使有效，也要向操作者说明会新增、替换或移动什么。

草稿追加过步骤就重新验证。若指向意料外的轨，回滚并按新快照重建，不要继续提交。

## `studio.commit_transaction` · 提交已核对的草稿

确认预检通过，且预检后用户未再修改目标。只提交一次，不再传 steps。记录草稿与后台操作的对应关系。

收到 accepted 和 operationId 后按操作编号轮询。成功再列轨、查片段、核对撤销历史。

工程发生变化时重新规划。已提交的后台工作用取消操作处理，不能用草稿回滚代替。

## `studio.rollback_transaction` · 放弃未提交的草稿

操作者拒绝方案或需要重排步骤时，指定仍未提交的草稿。停止该草稿的追加与验证。

核对 rolledBack，移除客户端草稿及预检记录。原来已存在的轨应仍在原位。

若编号失效，先查之前是否已提交。已完成的工程编辑要查看撤销历史，输出文件另查。

## `studio.get_operation_status` · 查询任务和分段结果

轮询同一工程里的操作。先读 state，再按结果种类取实体、传输明细、分析或生成页。取生成音频时另发只含公共字段、操作号和三个音频参数的请求。

记录 cancellable 和终态。音频请求用 audioClipIndex、audioFirstFrame、audioFrames，单次取 1 到 8192 帧，按实得帧数前进。

编号不属于当前工程时停止轮询。失败先读错误，超时保留原编号，不要重新提交写操作。

## `studio.cancel_operation` · 请求取消进行中的任务

先确认操作对应本次导入或渲染，状态允许取消。提交一次并继续查询，期间不要移动源文件。

cancellationRequested 表示已请求。等 cancelled、failed 或 succeeded，再核查已落地的工程内容与文件。

任务可能先一步成功。若不可取消，等结果后决定是否撤销或保留，不要连发停止。

## `studio.import_midi` · 导入标准 MIDI 文件

先授权读取。按需选 one_track 或 separate_tracks，目标可为 instrument、ai_instrument、ai_voice。保留当前时间图先关闭 useFileTiming。

按操作号查导入结果，回读第一条音符、首拍和最后一小节。对照有无合轨、变速和换拍。

出现损失或速度截限提示先确认差异，再决定 allowLoss、allowTempoClamp。乐谱 XML 走文件菜单。

## `studio.load_instrument` · 装入或替换乐器

取乐器类标识并核对目标轨。空位传 true。替换时传 false 和当前 expectedInstanceId，经用户确认后再执行。

按操作号等待装载完成，重新读轨道与实例，播放已知音高验证路由及音色。

目录过期就重新列举。占位变化时重新询问替换目标，不能猜实例号。

## `studio.get_render_status` · 核验渲染结果与警告

传最初收到的操作号。先等终态，分别推进产物、候选、警告的偏移，不把某一页长度当总文件数。

保存实际名称、产物索引与生命周期。需要分析某个结果时，将操作号和对应索引一起交给分析或波形工具。

任务已完成仍找不到文件时查最终名称、生命周期和写出位置。保留警告，避免盲目覆盖。
