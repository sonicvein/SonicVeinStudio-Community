# 接管、只读检查和走带 / Session

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="begin_control"></a>

## 01 申请独占控制 · 接管

```text
请以当前客户端的真实名称接管 Studio，接管成功后先等我。
```

```text
Take control under your real client name and wait.
```

先在 Studio 启用一次。核对控制提示里的客户端名，连接成功和接管成功是两步。

[`studio.begin_control` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#begin_control)

<a id="keep_control_alive"></a>

## 02 延长本次控制 · 会话

```text
本次核对还没结束，请给当前控制续期一次。
```

```text
Renew this active control once while I review.
```

只对仍有效的本次控制续期。空闲期限为 60 秒，已过期时不能靠续期恢复。

[`studio.keep_control_alive` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#keep_control_alive)

<a id="end_control"></a>

## 03 主动交回控制 · 会话

```text
结束这次 Studio 控制，把还在跑的任务单独列给我。
```

```text
List unfinished jobs before ending control. Leave them running.
```

先查任务再结束。结束会关闭本次监听，已提交的渲染可能继续。

[`studio.end_control` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#end_control)

<a id="get_status"></a>

## 04 读当前工程和走带 · 读取

```text
只告诉我工程名、是否正在播放、有没有未保存的修改。
```

```text
Report the project name, playback and unsaved state without making changes.
```

先看工程是否可用。位置以四分音符为单位，不能直接读作秒数。

[`studio.get_status` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#get_status)

<a id="list_tracks"></a>

## 05 按页找轨道 · 读取

```text
按工程顺序列出所有轨道名、类型、静音和独奏状态。
```

```text
List every track in order, including type, mute and solo.
```

每页最多 100 轨。对照总数，别漏掉下一页同名轨。

[`studio.list_tracks` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#list_tracks)

<a id="get_track_details"></a>

## 06 查轨道连接和实例 · 读取

```text
查一下主唱轨的路由、混音设置和设备槽，不改参数。
```

```text
Inspect the lead vocal routing, mix and device slots without editing.
```

先按名称和类型找轨，再看实际路由和槽位。轨名相同不表示设备相同。

[`studio.get_track_details` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#get_track_details)

<a id="get_timeline_summary"></a>

## 07 查看一段时间线 · 读取

```text
列出第 21 到 28 小节的速度、拍号、标记和片段。
```

```text
Read bars 21–28 including tempo, meter, markers and clips.
```

从第 21 小节查 8 小节。一次最多 64 小节，四类结果分别翻页，片段范围不等于实际发声范围。

[`studio.get_timeline_summary` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#get_timeline_summary)

<a id="transport"></a>

## 08 定位和试听 · 走带

```text
把播放头定位到第 25 小节第一拍，不开始播放。
```

```text
Locate bar 25 beat one without starting playback.
```

核对标尺和播放状态。定位按显示小节的第一拍执行，别把 25 当秒。

[`studio.transport` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/session.md#transport)
