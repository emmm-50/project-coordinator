# 项目对话

- 建聊用 `list_projects` 取 `projectId`，再用 `create_thread` 建本地项目对话（`project`、`local`）。附上级 `hostId`、`threadId`，记录模块对应的对话。
- `wait_threads` 每批 1–8 个目标，各用正式 `hostId`、`threadId`，续等将各自的 `cursor` 传给 `afterCursor`。仅有 `clientThreadId` 可先单独等，用 `list_threads` 核实。查细节用 `read_thread`。
- `send_message_to_thread` 只发增量，省略模型和档位。接回旧对话时说明职责和上报对象。

项目可视化用真实状态或日志，用户指定建聊时单独派工。

换主对话时交接任务、模块对话与职责、Git 和验证状态、下一步及依赖，按授权更新回报地址。
