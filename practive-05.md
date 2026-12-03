# 实践课 5：Pi Agent 源码泛读与功能定位

## 一、准备

项目本地目录 `F:\2026autumn\开源软件\实验课\PiAgent\pi-hunnu-2026`，启动编译产物：

```powershell
node .\packages\coding-agent\dist\cli.js
```

两次会话的模型都是 `deepseek-flash`。

交接单 `handoff.txt` 放在项目根目录，两行：

```text
待办：补充README.md的启动说明
启动命令：npm run demo -- --profile #25
```

提问时没有把这行命令写进问题，只让模型自己去读文件。写进去了模型不调工具也能答，这轮就没有工具事件可观察。

## 二、单轮工具调用

### 2.1 观察到的过程

输入是：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

这一轮的会话文件里，消息依次是 `system`、`user`、`assistant`（内容是 `toolCall: read`）、`toolResult`、`assistant`。一次输入带来了两次模型请求：第一次的响应只有一个工具调用，工具结果写进上下文后再请求一次，第二次的响应才是屏幕上那段回答。

回答里的两行与文件逐字相同，`#25` 没丢。`toolResult` 中两行之间是 `\r\n`，说明文件是在 Windows 下存的。

### 2.2 图 1

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant I as 交互与会话层<br/>interactive-mode.ts
    participant A as Agent 执行层<br/>agent.ts、agent-loop.ts
    participant M as 模型请求层<br/>stream-fn.ts、ai 适配器
    participant R as read 工具<br/>core/tools/read.ts

    U->>I: 输入提问并回车
    I->>I: defaultEditor.onSubmit 处理文本
    I->>A: session.prompt(text)，转到 Agent.prompt()
    A->>M: streamFunction(model, llmContext)
    Note over M: 适配器拼好请求发给远端模型<br/>远端按 SSE 返回增量，文本和工具调用分别累积
    M-->>A: assistant 消息，content 里是 toolCall read
    A->>A: 触发 message_update，界面上出现工具卡片
    A->>R: 执行 read，path 为 handoff.txt
    R->>R: fsOpen 取句柄，createReadStream 分块读取
    R-->>A: toolResult，两行原文
    A->>A: 结果 push 进 currentContext.messages
    A->>M: 第二次 streamFunction，上下文带上工具结果
    M-->>A: assistant 文本回答
    A-->>I: message_update 刷新、message_end 收尾
    I-->>U: 渲染最终回复
```

**图 1　单轮工具调用的代码级时序**

### 2.3 与源码的对应

入口在 `interactive-mode.ts` 里编辑器的 `onSubmit`。回车后的文本先过斜杠命令判断，普通输入交给 `session.prompt`，再往上是 `Agent.prompt()`，最后落到 `agent-loop.ts` 的 `await streamFunction(config.model, llmContext, ...)`。这三个名字就是图 1 中三根箭头的依据。

模型请求层只做翻译。适配器按模型 id 取地址和鉴权，把消息序列化成请求体，收增量时把文本片段和工具调用片段拼成同一条 assistant 消息。它不判断该不该调工具，也不碰文件系统。

`read` 这一层是文档点名要核对的。`read.ts` 里留了两套读法，用 `isStreamableRange` 判断走哪条：传了合法范围的走 `createReadStream` 分块读，其余情况用 `readFile` 整份进内存。这次调用只给了路径，没有 `offset` 和 `limit`，所以是流式那条，边解码边切行，只留要展示的部分，不是一次性 `fs.readFile`。读图片是另一个分支，那里取的是 Buffer。

回复的显示在同一个事件循环里。`message_update` 负责增量刷新，内容里一出现工具调用就在界面上建一张卡片；`message_end` 把流式状态定格成最终文本。用户看到的打字效果和工具卡片都出自这两处。

工具结果回到 Agent 之后是这样进上下文的：

```typescript
for (const result of toolResults) {
    currentContext.messages.push(result);
    newMessages.push(result);
}
```

循环继续，于是有了第二次请求，带的是 system、user、assistant（工具调用）、toolResult 四条。

## 三、恢复旧会话与新建会话

### 3.1 操作

退出 Pi，在同一目录加 `-c` 启动：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

`-c` 是 `--continue` 的简写，接当前目录最近的一个会话。启动后往上翻能看到 A 阶段那轮问答，说明历史回来了。接着问：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

![恢复原会话后的回答](<1.恢复原对话.png>)

**截图 1　恢复会话后起草的 README 启动说明**

然后在同一个进程里 `/new`，用同一个模型问完全相同的话：

![新建会话后的回答](<2.新建对话.png>)

**截图 2　新建会话后被问到同一句话**

### 3.2 两次结果

| | 恢复原会话 | 新建会话 |
| --- | --- | --- |
| 回答 | 写出 `npm run demo -- --profile #25`，并给了 `## 启动` 的草稿 | 说会话里没有这条信息，要我把交接单原文贴过去 |
| 工具调用 | 没有 | 没有 |
| 额外提到的 | `#25` 在 bash 里位于词首会被当成注释 | 需要哪些信息才能动笔 |

恢复后那次顺带指出，`#25` 跟在空格后面会被 bash 当注释，命令实际可能只传了 `npm run demo -- --profile`。它是在读文本，没执行过这条命令，但原文的每个字符都读到了。

### 3.3 图 2

```mermaid
flowchart TD
    S[A 阶段结束，Pi 已读到启动命令并回答] --> Q{下一次怎么启动}
    Q -->|退出后加 -c| L0[按当前工作目录找最近的会话]
    Q -->|同一进程里 /new| R0[新建一个空会话]
    L0 --> L1[打开 A 阶段那个会话文件]
    L1 --> L2[恢复出 system、user、工具调用、工具结果]
    L2 --> L3[输入与 A 相同的提问]
    L3 --> L4[请求体带上恢复的历史]
    L4 --> L5[写出完整命令，没有调工具]
    R0 --> R1[新会话里只有 /new 和这次提问]
    R1 --> R2[输入完全相同的提问]
    R2 --> R3[请求体只有系统提示和这次提问]
    R3 --> R4[答不上来，要求提供原文]
```

**图 2　恢复旧会话与新建会话的对照**

### 3.4 为什么能确定它用的是历史

有一点可以直接核对：`-c` 那次没有新建会话文件，B 阶段的问答被追加到 A 那个文件后面，修改时间从 17:06 变成 17:13。恢复走的是 `SessionManager.open`，打开的就是同一个文件。

另外两次回答是同一句话问出来的。上下文里有没有那两行 `toolResult`，结果差得很干净：有，命令连同 `#25` 一字不差；没有，模型连待办内容都不肯猜。同一个模型、同样的要求，差别只能来自上下文。

`/new` 那个文件里只有 `/new` 和这次提问，没有 A 阶段的任何消息，这点也印证了上面的判断。

## 四、小结

两个体会。一是 `-c` 认的是“当前目录最近的会话”，顺序不能反；先 `/new` 再退出，`-c` 接上的就是空会话，A 的记录找不回来。二是这套代码里会话就是磁盘上的一个 jsonl，恢复等于把文件重新读进来，没有别的隐藏状态，所以两次回答的差别能查到具体原因，而不是“模型有时记得有时不记得”。
