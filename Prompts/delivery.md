# 试听与文件交付 / Delivery

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="render_audio"></a>

## 52 把总线写为正式混音 · 写文件

```text
把已确认的主输出总线导成 48 kHz WAV，文件名用 Mix_01，重名时保留两份。
```

```text
Export a 48 kHz WAV from the confirmed main bus as Mix_01. Keep both on collision.
```

先定起止、尾音、采样率、位深、格式和输出授权。查最终文件并从头尾各听一次。

[`studio.render_audio` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/delivery.md#render_audio)

<a id="render_preview"></a>

## 53 生成限时试听片段 · 写文件

```text
从主输出总线导出前 20 秒临时 WAV，保留 10 分钟，放到已授权目录。
```

```text
Render a temporary WAV of the first 20 seconds of the main bus for ten minutes.
```

单总线，最长 120 秒，寿命 10–3600 秒。确认最终路径，不用临时文件交付。

[`studio.render_preview` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/delivery.md#render_preview)

<a id="render_stems"></a>

## 54 按轨输出一组文件 · 写文件

```text
仅导出已确认的底鼓、军鼓和顶置三轨，使用相同起止点。
```

```text
Render only the confirmed kick, snare and overhead tracks with matching boundaries.
```

对照轨道 ID、实际文件数与失败项。回导后要保持共同起点。

[`studio.render_stems` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/delivery.md#render_stems)

<a id="get_render_status"></a>

## 55 核验渲染结果与警告 · 读取

```text
查上一笔导出的进度和实际生成的文件，列出没交付的部分。
```

```text
Check the last export and list actual files, warnings and missing deliveries.
```

按渲染操作号查进度、终态和恢复信息。文件名计划不等于落盘清单。

[`studio.get_render_status` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/delivery.md#get_render_status)
