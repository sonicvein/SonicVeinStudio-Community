# 接管、只读检查和走带 / Session

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/session.md)

<a id="begin_control"></a>

## 01 申请独占控制 · `studio.begin_control`

填写用户能辨认的客户端名称。先完成 MCP 初始化，在等待接管的 Studio 实例上调用一次，不传上次的控制编号。

```json
{
  "clientName": "Score Desk"
}
```

**核对**　保存 controlId 和 idleTimeoutSeconds，核对客户端名称及界面状态。再调用 get_status。

**遇到问题**　显示另一客户端已接管时停止请求。请操作者确认当前会话，避免两个客户端反复争用。

[练习 / Try this](../../Prompts/session.md#begin_control)

<a id="keep_control_alive"></a>

## 02 延长本次控制 · `studio.keep_control_alive`

用户正在看预览、尚未决定是否提交时，在当前连接上及时续期。不要等到第 60 秒才发出。

```json
{
  "controlId": "K"
}
```

**核对**　成功返回 idleTimeoutSeconds。只更新控制期限，工程版本和后台进度仍需分别读取。

**遇到问题**　过期不能靠下一次心跳恢复。重新取得控制后重新读取工程、选择和任务。

[练习 / Try this](../../Prompts/session.md#keep_control_alive)

<a id="end_control"></a>

## 03 主动交回控制 · `studio.end_control`

先核对未结束的任务和待处理草稿，确认交接后在原连接调用。不要把它当成停止播放或取消导出。

```json
{
  "controlId": "K"
}
```

**核对**　检查 ended 为 true，在 Studio 确认接管提示已消失。清除客户端保存的本次引用。

**遇到问题**　未收到答复时先看 Studio 状态。不要继续用旧编号发送下一批编辑。

[练习 / Try this](../../Prompts/session.md#end_control)

<a id="get_status"></a>

## 04 读当前工程和走带 · `studio.get_status`

接管、切换工程、修改完成后各读一次。先看 available 和 state，再使用工程标识。

```json
{
  "controlId": "K"
}
```

**核对**　name、unsaved、playing 和 positionQuarters 分别表示工程名、未保存状态、播放状态和四分音符位置。保存同次读取的 projectEpoch 与 revision。

**遇到问题**　changing 时等待切换完成。no_project 时先在 Studio 中打开工程，unavailable 时停止写入。

[练习 / Try this](../../Prompts/session.md#get_status)

<a id="list_tracks"></a>

## 05 按页找轨道 · `studio.list_tracks`

按零起点偏移读取，每页 1 至 100 条。先按类型和名称筛选，再拿 id 核实同名轨，不能拿行号当标识。

```json
{
  "controlId": "K",
  "offset": 0,
  "limit": 20
}
```

**核对**　读取 tracks 中的 id、name、type、muted、soloed。用本页实际数量推进 offset，到 total 结束。

**遇到问题**　各页的工程标识或修订号不同就从第一页重读，避免删轨后错位。

[练习 / Try this](../../Prompts/session.md#list_tracks)

<a id="get_track_details"></a>

## 06 查轨道连接和实例 · `studio.get_track_details`

先从轨道列表取目标标识。改乐器、插槽或总线前读取一次，记录现有连接和实例。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T"
}
```

**核对**　按轨道类型查看 input、output、instrument 等可用字段。记录实例编号供替换前比对。

**遇到问题**　某些轨道没有乐器或音频输入。先查类型，切换工程后重新取得标识。

[练习 / Try this](../../Prompts/session.md#get_track_details)

<a id="get_timeline_summary"></a>

## 07 查看一段时间线 · `studio.get_timeline_summary`

从显示小节号开始，读取 1 至 64 小节。分开查看片段、标记、速度、拍号，不按固定四拍推算。

```json
{
  "controlId": "K",
  "startBar": 1,
  "barCount": 8
}
```

**核对**　从 clips、markers、tempos、timeSignatures 各自取 nextCursor。续读分别放入 clipCursor、markerCursor、tempoCursor、meterCursor，并带同一时间范围和原版本。

**遇到问题**　游标只属于原分组和范围。遇到变拍或编辑后版本失配，回到第一段重新定位。

[练习 / Try this](../../Prompts/session.md#get_timeline_summary)

<a id="transport"></a>

## 08 定位和试听 · `studio.transport`

locate 指定小节。定位后单独发 play，再发 stop。播放和停止时省略 bar。先查看外部同步状态。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "action": "locate",
  "bar": 5
}
```

**核对**　读命令回执，再用 get_status 检查 playing 和 positionQuarters。变拍时用时间线核对小节。

**遇到问题**　播放头未按预期移动，先核实当前工程和外部走带源。不要用改变速度代替定位。

[练习 / Try this](../../Prompts/session.md#transport)
