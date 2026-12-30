# 试听与文件交付 / Delivery

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/delivery.md)

<a id="render_audio"></a>

## 52 把总线写为正式混音 · `studio.render_audio`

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

**核对**　保存 operationId。成功后按实际产物名回读开头、尾部和声道。检查有无编码和写盘警告。

**遇到问题**　需要尾音时改用 extend 并给 maximumTailSeconds。trim 不带上限。编码必须匹配容器。

[练习 / Try this](../../Prompts/delivery.md#render_audio)

<a id="render_preview"></a>

## 53 生成限时试听片段 · `studio.render_preview`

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

**核对**　查询产物状态，在有效期内比较混响、声像和首拍。确认后另行发起正式导出。

**遇到问题**　过期先核对最新工程再重新生成。对外发送前确认使用的是正式文件。

[练习 / Try this](../../Prompts/delivery.md#render_preview)

<a id="render_stems"></a>

## 54 按轨输出一组文件 · `studio.render_stems`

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

**核对**　按产物页清点轨名与文件，记录跳过项、警告和实际时长。将结果对齐导入空工程复听。

**遇到问题**　少文件先查候选和警告，避免整批重导。检查共享返回与总线处理后再比较叠加响度。

[练习 / Try this](../../Prompts/delivery.md#render_stems)

<a id="get_render_status"></a>

## 55 核验渲染结果与警告 · `studio.get_render_status`

传最初收到的操作号。先等终态，分别推进产物、候选、警告的偏移，不把某一页长度当总文件数。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "operationId": "O",
  "artifactOffset": 0,
  "candidateOffset": 0,
  "warningOffset": 0,
  "renderLimit": 16
}
```

**核对**　保存实际名称、产物索引与生命周期。需要分析某个结果时，将操作号和对应索引一起交给分析或波形工具。

**遇到问题**　任务已完成仍找不到文件时查最终名称、生命周期和写出位置。保留警告，避免盲目覆盖。

[练习 / Try this](../../Prompts/delivery.md#get_render_status)
