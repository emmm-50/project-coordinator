# 开发中巡检

用于用户已同意让 Gemini 在线观察的长任务。派工时说明送往 Google 的目标、仓库和具体文件。先确认文件归属和授权，再登记。短任务和现场真机执行沿用原派工流程。

## 登记和结束

在有 `agy` 的本机运行。用正式的原 2 级聊天 ID 登记。文件可以尚未创建，每个 `--path` 给一个仓库相对文件名。天玑填实际 Git 根目录和同一 SSH 主机别名；本机仓库省略 `--ssh-host`。

```bash
w="$HOME/.codex/skills/project-coordinator/scripts/watchdog.py"
python3 "$w" register --task "$task" --owner "$thread_id" \
  --goal "$goal" --repo "$repo" --ssh-host "$ssh_host" --path "$file"
python3 "$w" status --task "$task"
python3 "$w" notes --task "$task"
python3 "$w" finish --task "$task"
```

登记时采集开工基线并启动本机巡检进程。应在写入前登记；一个路径上若混有无法区分来源的并行编辑，先由 1 级协调归属。远端只读采集，审查按增量送给本机 `agy`，采用 `gemini-code-review` 约定的 `plan` 模式和审查模型。不发送聊天记录。模块负责人核实具体意见并安排原实现者处理。

人工暂停用 `pause --task "$task"`，恢复用 `resume --task "$task"`。机器重启后，`status` 可查到未结束的任务，`start --task "$task"` 可重启仍处于活动状态的本机巡检。交付前读取意见，按既有规则验收，再用 `finish` 关闭本任务。未送达或历史意见可用 `notes` 查阅。

## 把意见带回原对话

日常在同一台机器切换项目时，把[四项命令型 hook](../hooks/watchdog.example.json)合并进用户级 `~/.codex/hooks.json`，保留其他处理器。每个项目直接复用这个入口；只有已登记的负责人对话会接收意见，送审文件仍以该任务登记的仓库和范围为准。只在单个项目试用时也可选择项目级 `.codex/hooks.json`。同一处理器只配置在一个层级。若从项目级迁至用户级，桌面会要求重新审阅并信任用户级来源。后台独立观察与 `notes` 查询也可单独使用。

编辑事件提示巡检程序近期有活动。天玑实际工作区由巡检进程独立读取，因此 3 级或远程工具写入已登记文件也能被观察到。原 2 级在桌面对话中亲自登记，程序会用该工具调用及其回执绑定当前回合。若由 1 级代登记，或原 2 进入后续回合继续施工，由原 2 执行 `python3 "$w" bind --task "$task"` 绑定这一轮。宿主未传递绑定信息时，意见留在 `notes`。

原 2 读到 hook 意见或从 `notes` 取回全文后，用 `python3 "$w" ack --task "$task" --digest "$digest"` 确认收件，使用意见附带的完整 digest。确认收件不代表接受该意见。未确认的意见每个已绑定回合最多提示一次，`pending_notes` 统计尚未确认的意见；`emitted_at` 只表示写出，`acknowledged_at` 表示负责人确认。交付前核对 `notes`，真机放行仍按任务单办理。

## 额度和覆盖范围

施工与审查的状态分别查看。Gemini 报额度暂停时由发起人接手已有必审项；额度恢复后可恢复审查。程序接到 App Server 的最终额度错误时，可将原始 `error` 通知通过标准输入交给 `record-error --task "$task"`。校验必须能对应目标会话和回合。这个命令是事件入口，当前版本未自动订阅桌面 App Server。只有账号限额或工作区暂时没变化时，施工原因保持未知。

同一版本送审失败后，`status` 显示 `retry_required` 和原因。代码发生变化后会评估新版本，也可用 `retry --task "$task"` 明确重试当前版本。SSH 读取临时失败会在后续巡检再次尝试。

状态默认保存在 `~/.local/state/codex-watchdog/`；不同进程使用同一个 `CODEX_WATCHDOG_STATE` 可以显式指定其他状态目录。后台进程的意外错误可查该目录中的 `worker.log`。
