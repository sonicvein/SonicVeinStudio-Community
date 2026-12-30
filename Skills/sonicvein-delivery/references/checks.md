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

## `studio.get_operation_status` · 查询任务和分段结果

轮询同一工程里的操作。先读 state，再按结果种类取实体、传输明细、分析或生成页。取生成音频时另发只含公共字段、操作号和三个音频参数的请求。

记录 cancellable 和终态。音频请求用 audioClipIndex、audioFirstFrame、audioFrames，单次取 1 到 8192 帧，按实得帧数前进。

编号不属于当前工程时停止轮询。失败先读错误，超时保留原编号，不要重新提交写操作。

## `studio.cancel_operation` · 请求取消进行中的任务

先确认操作对应本次导入或渲染，状态允许取消。提交一次并继续查询，期间不要移动源文件。

cancellationRequested 表示已请求。等 cancelled、failed 或 succeeded，再核查已落地的工程内容与文件。

任务可能先一步成功。若不可取消，等结果后决定是否撤销或保留，不要连发停止。

## `studio.analyze_audio` · 提交音频测量

一次选一个分析对象。原片段用 clipId，处理后的片段用 processedClipId，也可指定源 sourceId、已授权 path 或渲染任务和 artifactIndex。

用操作编号取分析状态、测量值和频谱分页。保留来源与处理方式，比较时使用相同口径。

无有效读数先查源是否在线、渲染是否结束和产物索引。不要把缺失值记录为零分贝。

## `studio.get_waveform` · 按时间取波形峰值

选第一个显示声道，把一秒划分为 256 列。列数 1 到 2048。读取渲染产物时改用 renderOperationId 与 artifactIndex。

片段返回 bins，按各列 state 判断能否读 minimum、maximum。渲染源若返回操作号，继续取波形页。

空列不代表静音。核对声道数、源边界及区间，先缩小范围再增加列数。峰值不能还原逐帧音频。

## `studio.render_audio` · 把总线写为正式混音

先授权输出目录。指定总线，不能同时给轨列表。示例输出 48 kHz、24 位 WAV，保留同名旧件。局部导出同时给首尾纳秒。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "directory": "/Print",
  "fileNameStem": "Mix",
  "busId": "B",
  "sampleRateHz": 48000,
  "format": "wav",
  "encoding": "pcm_s24",
  "collision": "keep_both",
  "tail": "trim"
}
```

保存 operationId。成功后按实际产物名回读开头、尾部和声道。检查有无编码和写盘警告。

需要尾音时改用 extend 并给 maximumTailSeconds。trim 不带上限。编码必须匹配容器。

## `studio.render_preview` · 生成限时试听片段

指定总线、目录与明确区间。示例试听 8 秒，有效期 600 秒。允许 10 到 3600 秒，时长和保留期是两个量。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "directory": "/Print",
  "busId": "B",
  "sampleRateHz": 48000,
  "firstNanosecond": 0,
  "lastNanosecond": 8000000000,
  "lifetimeSeconds": 600
}
```

查询产物状态，在有效期内比较混响、声像和首拍。确认后另行发起正式导出。

过期先核对最新工程再重新生成。对外发送前确认使用的是正式文件。

## `studio.render_stems` · 按轨输出一组文件

提供非空轨标识列表，不传 busId。统一起点、范围和格式。需要保留空间效果时指定尾音上限，示例为 3 秒。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "directory": "/Print",
  "fileNameStem": "Band",
  "trackIds": [
    "T1",
    "T2"
  ],
  "sampleRateHz": 48000,
  "format": "wav",
  "encoding": "pcm_s24",
  "collision": "keep_both",
  "tail": "extend",
  "maximumTailSeconds": 3
}
```

按产物页清点轨名与文件，记录跳过项、警告和实际时长。将结果对齐导入空工程复听。

少文件先查候选和警告，避免整批重导。检查共享返回与总线处理后再比较叠加响度。

## `studio.get_render_status` · 核验渲染结果与警告

传最初收到的操作号。先等终态，分别推进产物、候选、警告的偏移，不把某一页长度当总文件数。

保存实际名称、产物索引与生命周期。需要分析某个结果时，将操作号和对应索引一起交给分析或波形工具。

任务已完成仍找不到文件时查最终名称、生命周期和写出位置。保留警告，避免盲目覆盖。
