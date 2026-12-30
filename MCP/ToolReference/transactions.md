# 批量编辑与任务跟踪 / Transactions

[目录及占位符 / Index and placeholders](README.md) · [提示词 / Prompts](../../Prompts/transactions.md)

<a id="begin_transaction"></a>

## 25 打开一份编辑草稿 · `studio.begin_transaction`

用刚读到的工程和修订建立草稿。先记录基线轨数与选区，再把需要一起确认的步骤放进同一份草稿。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "revision": 7
}
```

**核对**　保存整数 transactionId。此时不应在时间线上寻找新轨，下一步用 apply_edits 追加。

**遇到问题**　切换工程后放弃原方案，从新工程重新选目标。不要把草稿编号当操作编号查询。

[练习 / Try this](../../Prompts/transactions.md#begin_transaction)

<a id="apply_edits"></a>

## 26 追加步骤或直接提交 · `studio.apply_edits`

示例的第二步取第一步新建的第一个对象。步骤编号在草稿中应唯一。带 transactionId 时追加。直接执行时移除它并传工程与修订，不能同时传两套定位字段。

```json
{
  "controlId": "K",
  "transactionId": 5,
  "steps": [
    {
      "id": 1,
      "kind": "create_tracks",
      "role": "midi",
      "count": 1,
      "name": "Intro"
    },
    {
      "id": 2,
      "kind": "create_midi_clip",
      "track": {
        "step": 1,
        "index": 0
      },
      "startTick": 0,
      "endTick": 1920
    }
  ]
}
```

**核对**　草稿返回 appended 与原编号，接着验证。直接提交返回受理状态和 operationId，要等终态。

**遇到问题**　检查引用是否指向前面的产物、索引是否越界。直接执行超时先查实际轨数，避免重建一次。

[练习 / Try this](../../Prompts/transactions.md#apply_edits)

<a id="validate_edits"></a>

## 27 预检草稿影响 · `studio.validate_edits`

提交前检查所有步骤。分页沿用 observationId，分别推进 diagnosticOffset 与 impactOffset，避免把影响列表误当错误数。

```json
{
  "controlId": "K",
  "transactionId": 5,
  "limit": 20
}
```

**核对**　阅读 valid、诊断和受影响对象。即使有效，也要向操作者说明会新增、替换或移动什么。

**遇到问题**　草稿追加过步骤就重新验证。若指向意料外的轨，回滚并按新快照重建，不要继续提交。

[练习 / Try this](../../Prompts/transactions.md#validate_edits)

<a id="commit_transaction"></a>

## 28 提交已核对的草稿 · `studio.commit_transaction`

确认预检通过，且预检后用户未再修改目标。只提交一次，不再传 steps。记录草稿与后台操作的对应关系。

```json
{
  "controlId": "K",
  "transactionId": 5
}
```

**核对**　收到 accepted 和 operationId 后按操作编号轮询。成功再列轨、查片段、核对撤销历史。

**遇到问题**　工程发生变化时重新规划。已提交的后台工作用取消操作处理，不能用草稿回滚代替。

[练习 / Try this](../../Prompts/transactions.md#commit_transaction)

<a id="rollback_transaction"></a>

## 29 放弃未提交的草稿 · `studio.rollback_transaction`

操作者拒绝方案或需要重排步骤时，指定仍未提交的草稿。停止该草稿的追加与验证。

```json
{
  "controlId": "K",
  "transactionId": 5
}
```

**核对**　核对 rolledBack，移除客户端草稿及预检记录。原来已存在的轨应仍在原位。

**遇到问题**　若编号失效，先查之前是否已提交。已完成的工程编辑要查看撤销历史，输出文件另查。

[练习 / Try this](../../Prompts/transactions.md#rollback_transaction)

<a id="get_operation_status"></a>

## 30 查询任务和分段结果 · `studio.get_operation_status`

轮询同一工程里的操作。先读 state，再按结果种类取实体、传输明细、分析或生成页。取生成音频时另发只含公共字段、操作号和三个音频参数的请求。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "operationId": "O",
  "entityLimit": 16
}
```

**核对**　记录 cancellable 和终态。音频请求用 audioClipIndex、audioFirstFrame、audioFrames，单次取 1 到 8192 帧，按实得帧数前进。

**遇到问题**　编号不属于当前工程时停止轮询。失败先读错误，超时保留原编号，不要重新提交写操作。

[练习 / Try this](../../Prompts/transactions.md#get_operation_status)

<a id="cancel_operation"></a>

## 31 请求取消进行中的任务 · `studio.cancel_operation`

先确认操作对应本次导入或渲染，状态允许取消。提交一次并继续查询，期间不要移动源文件。

```json
{
  "controlId": "K",
  "projectEpoch": "P",
  "operationId": "O"
}
```

**核对**　cancellationRequested 表示已请求。等 cancelled、failed 或 succeeded，再核查已落地的工程内容与文件。

**遇到问题**　任务可能先一步成功。若不可取消，等结果后决定是否撤销或保留，不要连发停止。

[练习 / Try this](../../Prompts/transactions.md#cancel_operation)
