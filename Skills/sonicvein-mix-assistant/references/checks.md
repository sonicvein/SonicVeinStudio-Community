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

## `studio.get_operation_status` · 查询任务和分段结果

轮询同一工程里的操作。先读 state，再按结果种类取实体、传输明细、分析或生成页。取生成音频时另发只含公共字段、操作号和三个音频参数的请求。

记录 cancellable 和终态。音频请求用 audioClipIndex、audioFirstFrame、audioFrames，单次取 1 到 8192 帧，按实得帧数前进。

编号不属于当前工程时停止轮询。失败先读错误，超时保留原编号，不要重新提交写操作。

## `studio.cancel_operation` · 请求取消进行中的任务

先确认操作对应本次导入或渲染，状态允许取消。提交一次并继续查询，期间不要移动源文件。

cancellationRequested 表示已请求。等 cancelled、failed 或 succeeded，再核查已落地的工程内容与文件。

任务可能先一步成功。若不可取消，等结果后决定是否撤销或保留，不要连发停止。

## `studio.get_metering` · 读取一次轨道电平快照

让目标段播放，指定轨标识观测电平来源。续页原样传回 cursor 中的轨道、观测编号和偏移。

按同一次观测汇总来源。换一个播放位置要发起新观测，保留对应位置供比较。

无读数时查是否正在播放和信号是否经过目标。实时电平与整段离线测量应分别判断。

## `studio.list_plugins` · 按页浏览可用插件

先读已发现的插件，按格式、类别和 classId 确认目标。翻页传回带 revision 和 offset 的 cursor。

保留本轮目录版本供加载时用作 catalogRevision。目录版本和工程修订分别记录。

重新扫描后游标可能过期，回到第一页。目录中缺项时先在 Studio 核实安装与扫描结果。

## `studio.load_instrument` · 装入或替换乐器

取乐器类标识并核对目标轨。空位传 true。替换时传 false 和当前 expectedInstanceId，经用户确认后再执行。

按操作号等待装载完成，重新读轨道与实例，播放已知音高验证路由及音色。

目录过期就重新列举。占位变化时重新询问替换目标，不能猜实例号。

## `studio.insert_effect` · 在指定槽装入效果器

从目录取 vst3 或 svx 效果，核实插入顺序和槽索引。替换占用槽须指定 expectedInstanceId 并将 expectedEmpty 设为 false。

等待操作成功，再从该槽读取新实例。用同一段比较插入前后，检查峰值。

槽已被移动时重新定位实例。加载失败先查格式、插件类型和宿主状态，不要自动改插到别的槽。

## `studio.list_plugin_parameters` · 读取实例参数快照

首次定位轨与实例。效果器带 slot，乐器选 instrument。翻页用 observationId、offset、limit。结束时单独传 releaseObservationId 和控制编号。

保存观测编号与参数的 keyHex，记录原值。参数显示名称可能相同，修改前核对实例和键。

若实例被移除或更换，丢弃旧快照。重新观测后再向用户展示可写参数。

## `studio.set_plugin_parameters` · 写入一组归一化参数

使用刚取得的键，值域 0 到 1。打印的 0.35 表示归一化位置，不能直接解释成 0.35 dB。先小幅改变一项。

逐项读 results 中的状态，重新观测实际值，等响度试听后释放快照。

部分失败时先比对已经生效的项目。若要恢复，使用保存的原值和有效观测。

## `studio.set_track_mix` · 改变推子、声像或开关

gain 用 -144 到 12 dB。pan 指定 side 为 left 或 right，value 在 -1 到 1。mute 和 solo 传 enabled。先明确是否 followGroups。

核查目标与同组轨的状态，播放相同位置对比。需要指定音乐位置时使用 positionTick。

邻轨意外变化先看分组和自动化，再查操作结果。恢复前取最新修订。

## `studio.edit_automation` · 观察并编辑自动化曲线

从 observe 开始。发送需 sendId，插件需 instanceId 和 keyHex。read 续页。apply 传 observationId、timeBase 与 edits，支持 insert、replace、erase。

musical 位置以百万分之一工程 tick 计，sample 用工程采样点。插点由调用方给 pointId。等待操作完成再读曲线，最后 release。

先分清初始锚点与已写入的点。目标或时基不匹配时重新观测，避免按普通 tick 写入极短的曲线。

## `studio.get_render_status` · 核验渲染结果与警告

传最初收到的操作号。先等终态，分别推进产物、候选、警告的偏移，不把某一页长度当总文件数。

保存实际名称、产物索引与生命周期。需要分析某个结果时，将操作号和对应索引一起交给分析或波形工具。

任务已完成仍找不到文件时查最终名称、生命周期和写出位置。保留警告，避免盲目覆盖。
