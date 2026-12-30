# 批量编辑与任务跟踪 / Transactions

[提示词目录 / Index](README.md) · [先连接 / Connect](../MCP/QuickStart/)

请逐条使用，在副本上操作。Use one at a time on a copy.

<a id="begin_transaction"></a>

## 25 打开一份编辑草稿 · 计划

```text
为接下来新建钢琴轨和空片段开一个事务，先不提交。
```

```text
Open a draft for a piano track with an empty clip. Do not submit.
```

绑定当前工程和修订号，记住本次事务标识。打开计划后轨道还没出现。

[`studio.begin_transaction` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/transactions.md#begin_transaction)

<a id="apply_edits"></a>

## 26 追加步骤或直接提交 · 有条件写入

```text
只向刚才的事务追加新建乐器轨和四小节空片段两步，不要直接执行。
```

```text
Append the track and four-bar clip to that draft only. Never submit directly.
```

必须指明事务。使用工程标识和修订号直接提交批次会真的修改工程。

[`studio.apply_edits` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/transactions.md#apply_edits)

<a id="validate_edits"></a>

## 27 预检草稿影响 · 读取

```text
先校验这份计划，把错误、警告和影响对象列全，别提交。
```

```text
Validate this draft and list all diagnostics and affected objects. Do not commit.
```

诊断与影响可能分页。通过预检仍需检查工程有没有变化。

[`studio.validate_edits` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/transactions.md#validate_edits)

<a id="commit_transaction"></a>

## 28 提交已核对的草稿 · 修改

```text
按刚才预检通过的版本提交这份事务，只执行一次。
```

```text
Submit the approved validated draft exactly once.
```

作为一次原子操作提交。等待最终状态后核对新轨、片段和修订号。

[`studio.commit_transaction` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/transactions.md#commit_transaction)

<a id="rollback_transaction"></a>

## 29 放弃未提交的草稿 · 计划

```text
这份计划不用了，丢弃它，保留原工程。
```

```text
Discard only the uncommitted draft. Keep my project unchanged.
```

只撤掉未提交的事务。已提交的工程编辑需另查历史。

[`studio.rollback_transaction` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/transactions.md#rollback_transaction)

<a id="get_operation_status"></a>

## 30 查询任务和分段结果 · 读取

```text
查看刚才导入任务的进度，完成后列出真正创建的对象。
```

```text
Check that import job and report the objects actually created.
```

按操作号查看终态、诊断和分页结果。不要看到操作号就报成功。

[`studio.get_operation_status` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/transactions.md#get_operation_status)

<a id="cancel_operation"></a>

## 31 请求取消进行中的任务 · 取消

```text
只取消刚才那次试听渲染，别动其他任务。
```

```text
Request cancellation of the specified preview only and check its final state.
```

再次查询同一任务。可能已完成或无法取消，仍需检查实际输出。

[`studio.cancel_operation` · 参数与恢复 / Arguments and recovery](../MCP/ToolReference/transactions.md#cancel_operation)
