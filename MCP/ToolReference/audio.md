# 导入、分析与电平 / Audio

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/audio.md)

<a id="import_midi"></a>

## 32 导入标准 MIDI 文件 · `studio.import_midi`

先授权读取。按需选 one_track 或 separate_tracks，目标可为 instrument、ai_instrument、ai_voice。保留当前时间图先关闭 useFileTiming。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "paths": [
    "/Scores/intro.mid"
  ],
  "layout": "separate_tracks",
  "destination": "instrument",
  "positionNanoseconds": 0,
  "useFileTiming": false
}
```

**核对**　按操作号查导入结果，回读第一条音符、首拍和最后一小节。对照有无合轨、变速和换拍。

**遇到问题**　出现损失或速度截限提示先确认差异，再决定 allowLoss、allowTempoClamp。乐谱 XML 走文件菜单。

[练习 / Try this](../../Prompts/audio.md#import_midi)

<a id="import_audio"></a>

## 33 把音频加入工程或素材池 · `studio.import_audio`

位置为 2 秒。copy 复制素材，reference 依赖原文件。多声道可考虑 split_unassigned 和 splitChannels。仅入池时用 poolOnly。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "paths": [
    "/Takes/vocal.wav"
  ],
  "positionNanoseconds": 2000000000,
  "layout": "separate_tracks",
  "storage": "copy",
  "channelPolicy": "infer_mono_stereo",
  "encoding": "pcm24"
}
```

**核对**　取得操作号后核对文件数、轨数、声道与片段起点。只入池时去素材池查找。

**遇到问题**　先核对授权对象和路径。若素材已入池而时间线为空，检查仅入池选项，避免再次复制。

[练习 / Try this](../../Prompts/audio.md#import_audio)

<a id="analyze_audio"></a>

## 34 提交音频测量 · `studio.analyze_audio`

一次选一个分析对象。原片段用 clipId，处理后的片段用 processedClipId，也可指定源 sourceId、已授权 path 或渲染任务和 artifactIndex。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "clipId": "C"
}
```

**核对**　用操作编号取分析状态、测量值和频谱分页。保留来源与处理方式，比较时使用相同口径。

**遇到问题**　无有效读数先查源是否在线、渲染是否结束和产物索引。不要把缺失值记录为零分贝。

[练习 / Try this](../../Prompts/audio.md#analyze_audio)

<a id="get_waveform"></a>

## 35 按时间取波形峰值 · `studio.get_waveform`

选第一个显示声道，把一秒划分为 256 列。列数 1 到 2048。读取渲染产物时改用 renderOperationId 与 artifactIndex。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "clipId": "C",
  "channel": 0,
  "firstNanosecond": 0,
  "lastNanosecond": 1000000000,
  "columns": 256
}
```

**核对**　片段返回 bins，按各列 state 判断能否读 minimum、maximum。渲染源若返回操作号，继续取波形页。

**遇到问题**　空列不代表静音。核对声道数、源边界及区间，先缩小范围再增加列数。峰值不能还原逐帧音频。

[练习 / Try this](../../Prompts/audio.md#get_waveform)

<a id="get_metering"></a>

## 36 读取一次轨道电平快照 · `studio.get_metering`

让目标段播放，指定轨标识观测电平来源。续页原样传回 cursor 中的轨道、观测编号和偏移。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7,
  "trackId": "T",
  "limit": 16
}
```

**核对**　按同一次观测汇总来源。换一个播放位置要发起新观测，保留对应位置供比较。

**遇到问题**　无读数时查是否正在播放和信号是否经过目标。实时电平与整段离线测量应分别判断。

[练习 / Try this](../../Prompts/audio.md#get_metering)
