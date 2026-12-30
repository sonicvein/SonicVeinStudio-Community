# 官方 Skills / Official skills

[连接 Studio / Connect](../MCP/QuickStart/) · [实战 / Examples](../MCP/Examples/) · [校验值 / Checksums](SHA256SUMS)

按任务选一套，点 ZIP 下载，解压后保留顶层同名文件夹。把它放入客户端支持的 Skills 目录，或通过客户端导入。若使用本机 Codex，可将文件夹放入 `~/.codex/skills/`。检查文件夹下直接有 `SKILL.md`，重新载入后在新对话用 `$` 加目录名调用。仅希望使用提示词时无需安装。升级前保留自己的改动，卸载时移出对应目录。

Each archive contains a self-contained instruction folder. Check its contents, extract the folder into your client's skills directory, reload and invoke by name. Connect Studio separately. These files contain no credentials or executable installer. For clients without skill support use the [prompts](../Prompts/).

## 工程核对与会话管理 / Session guide

Inspect a Sonic Vein Studio project, manage selection, markers, transport, named tracks and session handoff.

[下载 ZIP / Download](https://github.com/sonicvein/SonicVeinStudio-Community/raw/refs/heads/main/Skills/sonicvein-session-guide.zip) · [查看指令 / Inspect](sonicvein-session-guide/SKILL.md) · [跟练 / Try](../MCP/Examples/session-guide.md)

```text
$sonicvein-session-guide 只读列出前五轨和第 25 小节前后的标记，遇到重名轨分别说明。
```

## MIDI 编曲与变拍 / MIDI arranger

Build MIDI phrases, tempo and meter maps or staged track arrangements in Sonic Vein Studio.

[下载 ZIP / Download](https://github.com/sonicvein/SonicVeinStudio-Community/raw/refs/heads/main/Skills/sonicvein-arranger.zip) · [查看指令 / Inspect](sonicvein-arranger/SKILL.md) · [跟练 / Try](../MCP/Examples/arranger.md)

```text
$sonicvein-arranger 在练习副本规划四小节钢琴动机，先给音符表和事务预检，暂不提交。
```

## AI 人声与演奏 / Voice and instrumentation

Prepare AI singing and instrument performances in Sonic Vein Studio, including pronunciation, expression and score techniques.

[下载 ZIP / Download](https://github.com/sonicvein/SonicVeinStudio-Community/raw/refs/heads/main/Skills/sonicvein-vocal-producer.zip) · [查看指令 / Inspect](sonicvein-vocal-producer/SKILL.md) · [跟练 / Try](../MCP/Examples/vocal-producer.md)

```text
$sonicvein-vocal-producer 只预览把“清风”分给已确认的两个音，报告分字、覆盖风险和缺失信息。
```

## 插件与混音 / Mix assistant

Inspect routing, load an instrument or insert, and adjust mix or automation in Sonic Vein Studio.

[下载 ZIP / Download](https://github.com/sonicvein/SonicVeinStudio-Community/raw/refs/heads/main/Skills/sonicvein-mix-assistant.zip) · [查看指令 / Inspect](sonicvein-mix-assistant/SKILL.md) · [跟练 / Try](../MCP/Examples/mix-assistant.md)

```text
$sonicvein-mix-assistant 只查看房间轨的编组、推子与音量自动化，列出改到 −9 dB 会影响的对象。
```

## 录音与音频检查 / Audio inspector

Inspect audio imports, channel peaks, metering and spectral measurements in Sonic Vein Studio.

[下载 ZIP / Download](https://github.com/sonicvein/SonicVeinStudio-Community/raw/refs/heads/main/Skills/sonicvein-audio-inspector.zip) · [查看指令 / Inspect](sonicvein-audio-inspector/SKILL.md) · [跟练 / Try](../MCP/Examples/audio-inspector.md)

```text
$sonicvein-audio-inspector 查看指定军鼓片段开头一秒，区分没有数据、静音和峰值，保留原位置。
```

## 试听与文件交付 / Delivery

Render temporary previews, final mixes and stems, then reconcile files and warnings in Sonic Vein Studio.

[下载 ZIP / Download](https://github.com/sonicvein/SonicVeinStudio-Community/raw/refs/heads/main/Skills/sonicvein-delivery.zip) · [查看指令 / Inspect](sonicvein-delivery/SKILL.md) · [跟练 / Try](../MCP/Examples/delivery.md)

```text
$sonicvein-delivery 先列出主输出前 20 秒的试听计划，标明总线、目录和保留时间，暂不写文件。
```
