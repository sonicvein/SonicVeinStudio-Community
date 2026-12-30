# 用 AI 操作 Sonic Vein Studio / MCP Control

适用于包含 MCP 控制的 Studio 2.0.0 开发版。先在练习副本里只读核对工程。支持的实际操作以本次连接的工具目录为准。

```text
请通过 Studio MCP 只读核对当前工程。报出工程名、未保存状态、是否播放，以及前五轨的名称和类型。不要播放、选轨、编辑、保存或导出。无法读取时，告诉我停在哪一步。
```

Start with a copy. Connect locally and ask the agent for the project name and first five tracks without changing anything. Compare the answer with Studio before allowing edits.

| 我想做什么 / Task | 入口 / Start here |
| --- | --- |
| 让客户端读到第一个工程 / First connection | [快速入门](QuickStart/) · [客户端配置与排障](ClientConfiguration/) |
| 直接复制一句话 / Copy a prompt | [8 组、55 条中英提示词](../Prompts/) |
| 在自己的素材上跟练 / Practice on your own media | [6 个实战案例](Examples/) |
| 重复使用一套工作方法 / Install a workflow | [6 套官方 Skills](../Skills/) |
| 开发客户端 / Build a client | [工具参考](ToolReference/) · [输入定义](ToolReference/schemas.json) · [参数样例](ToolReference/arguments.json) |

**控制范围**　Agent 通过客户端调用工具。Skill 提供工作步骤，提示词给出本次任务。安装 Skill 不会自动连接、接管或授权文件。请按任务单独授权。无需下载内部工程、音色或录音。

## 社区交流 / Discussions

使用现有讨论区，发帖时保留相应标题前缀，便于其他人搜索。Post in Chinese or English. Keep the topic prefix, Studio version and steps. Remove tokens, local paths, personal data and unlicensed material before posting.

- [MCP 接入与问答 / Q&A](https://github.com/sonicvein/SonicVeinStudio-Community/discussions/new?category=q-a&title=%5BMCP%5D%20) · 客户端、系统、停止在哪个状态
- [分享 Skill / Skills](https://github.com/sonicvein/SonicVeinStudio-Community/discussions/new?category=show-and-tell&title=%5BSkill%5D%20) · 适用任务、读写范围和测试版本
- [提示词交流 / Prompts](https://github.com/sonicvein/SonicVeinStudio-Community/discussions/new?category=show-and-tell&title=%5BPrompt%5D%20) · 原话、预期与实测差异
- [工作流展示 / Workflows](https://github.com/sonicvein/SonicVeinStudio-Community/discussions/new?category=show-and-tell&title=%5BWorkflow%5D%20) · 起始状态、步骤与验收方法
- [开发者交流 / Developers](https://github.com/sonicvein/SonicVeinStudio-Community/discussions/new?category=general&title=%5BMCP%20Dev%5D%20) · 工具名、脱敏参数和预期行为

[浏览社区 / Browse](https://github.com/sonicvein/SonicVeinStudio-Community/discussions) · [反馈问题或建议 / Report](https://github.com/sonicvein/SonicVeinStudio-Community/issues/new/choose)
