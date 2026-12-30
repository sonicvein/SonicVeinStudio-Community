# 只改房间轨，保留主唱链路 / Mix assistant

Set an absolute room level without following the group, then inspect one specific plug-in instance.

[返回实战目录](README.md) · [查看 Skill](../../Skills/sonicvein-mix-assistant/SKILL.md)

在副本里准备房间轨、主唱轨和一条空乐器轨。先在 Studio 选一段可重复试听的八小节。记下原推子和编组。

## 第 1 步

```text
只读房间轨的输出、编组、推子和音量自动化。再列出主唱压缩器的槽位、实例和 Mix 参数。没有压缩器时列可用候选，不装载。
```

**核对**　对照通道与所在总线。自动化先观察和翻页，初始锚点与实际写入点分开记录。对同名效果器比对厂商、格式和槽号。

## 第 2 步

```text
若无自动化覆盖，把唯一房间轨推子设到绝对值 −9 dB，不跟随编组。保留其他轨道和选择，回读目标及邻轨。
```

**核对**　若原来为 −6 dB，本次只降低 3 dB。检查电平与回读，若播放时跳回先查自动化模式。需要恢复时用新修订和保存的原值。

## 第 3 步

```text
在空乐器槽加载我选好的钢琴。只在已确认的空主唱槽插入选定压缩器，已有则跳过。先读取实际参数，等我核对 Mix 的键再写归一化值 0.30。
```

**核对**　核对目录修订、插件实例、参数键。若没有 Mix 就停。写入后检查每项是否入队并重新观测，不能把 0.30 直接解释为屏幕上的 30%。结束释放快照，试听保持相同监听电平。

## 相关工具与可选分支 / Tools and optional steps

- [查轨道连接和实例](../ToolReference/session.md#get_track_details) · [复制提示词 / Prompt](../../Prompts/session.md#get_track_details)
- [读取一次轨道电平快照](../ToolReference/audio.md#get_metering) · [复制提示词 / Prompt](../../Prompts/audio.md#get_metering)
- [按页浏览可用插件](../ToolReference/mix.md#list_plugins) · [复制提示词 / Prompt](../../Prompts/mix.md#list_plugins)
- [装入或替换乐器](../ToolReference/mix.md#load_instrument) · [复制提示词 / Prompt](../../Prompts/mix.md#load_instrument)
- [在指定槽装入效果器](../ToolReference/mix.md#insert_effect) · [复制提示词 / Prompt](../../Prompts/mix.md#insert_effect)
- [读取实例参数快照](../ToolReference/mix.md#list_plugin_parameters) · [复制提示词 / Prompt](../../Prompts/mix.md#list_plugin_parameters)
- [写入一组归一化参数](../ToolReference/mix.md#set_plugin_parameters) · [复制提示词 / Prompt](../../Prompts/mix.md#set_plugin_parameters)
- [改变推子、声像或开关](../ToolReference/mix.md#set_track_mix) · [复制提示词 / Prompt](../../Prompts/mix.md#set_track_mix)
- [观察并编辑自动化曲线](../ToolReference/mix.md#edit_automation) · [复制提示词 / Prompt](../../Prompts/mix.md#edit_automation)
