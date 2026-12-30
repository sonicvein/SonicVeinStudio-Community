# 配置本机客户端 / Local client setup

使用支持 Streamable HTTP、Bearer 认证以及有状态 MCP 会话的客户端。这里的字段描述不绑定特定客户端的菜单版本。

| 客户端字段 / Field | 填写方法 / Value |
| --- | --- |
| URL / Server URL | 复制 Studio 本次显示的完整连接地址，保留末尾路径。Use the displayed local URL unchanged. |
| Transport | 选 Streamable HTTP。不要把地址填进本地可执行命令栏。 |
| Bearer token | 仅在专用认证字段粘贴本次值。若客户端要求 Authorization 头，使用 Bearer 加一个空格再加值，避免双前缀。Use the secure credential field. |
| Client name | 用自己能识别的名称，核对 Studio 显示的接管方。Check the controller name. |

连接前先了解所用客户端把哪些工程资料发送给模型服务。公开发帖前移除令牌、路径和未授权内容。

## 开发者的首次读取 / First tool call

完成协议初始化后保持同一会话，先调用 `tools/list`。下面仅显示 `tools/call` 的 `params`。把示例名称换为真实客户端名。

```json
{"name":"studio.begin_control","arguments":{"clientName":"Studio Practice"}}
```

```json
{"name":"studio.get_status","arguments":{"controlId":"K"}}
```

K 取自上一步的 controlId。先检查 available、state 和工程身份。读写以实时的 projectEpoch、revision 为准。使用 idleTimeoutSeconds 安排续期，当前空闲期限为 60 秒。已失效时先重新连接并核对工程。除非用户要求，勿在任务结束后一直续期。

Initialize once, keep the same MCP session, list tools and claim control. Substitute the returned control ID. Refresh the project identity after a switch. Track accepted operations to a terminal state before reporting success. Renew only while needed. Release observations and close control when finished.

## 出现问题时 / Troubleshooting

| 现象 | 操作 |
| --- | --- |
| 未列出工具 | 核对本机地址、传输和本次认证。没有启用该功能的版本无法使用。 |
| 列得出工具但读不到工程 | 核对独占控制和本次 controlId。没有工程时先手动打开副本。 |
| 看不到文件授权 | 接管后在 **文件访问 → 授权访问** 选择读取文件、读取文件夹或设置输出文件夹。读取不授予写出。 |
| 修改冲突 | 刷新工程、修订和目标。先比对差异，放弃过时草稿。 |
| 渲染超时 | 保留 operationId，先核对任务与产物。关闭控制不保证停止任务。不要重复导出。 |

[工具参考 / Tool reference](../ToolReference/) · [首次连接 / First read](../QuickStart/)
