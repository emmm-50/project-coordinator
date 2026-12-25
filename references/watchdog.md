# 授权长任务巡检

仅在用户授权向 Google 发送指定仓库、目标和文件的巡检材料时使用。由负责验收和处理意见的直属负责人在有 `agy` 的本机登记，用其正式 Codex 对话 ID 收件。省略模块负责人时由承担该职责的负责人收件。

使用已安装的 Watchdog。同一负责人对话只能有一项未结束的巡检。同一任务内可按授权登记多个文件。不要为并行方便合并不同授权范围，也不要复用其他任务的收件人。

```bash
w="$HOME/.codex/skills/project-coordinator/scripts/watchdog.py"
python3 "$w" register --task "$task" --owner "$thread_id" \
  --goal "$goal" --repo "$repo" --path "$file"
```

使用实际 Git 根目录。远端加 `--ssh-host "$ssh_host"`，沿用同一 SSH 别名。每个文件一个相对路径 `--path`，允许尚未创建的文件。若已有任务占用收件对话，暂停旧巡检也不会释放名额。只协调受影响的工作，其他已获授权的独立工作继续。

后续用 `python3 "$w" <命令> --task "$task"`。

- `bind` 绑定当前回合。负责人亲自登记时 hook 自动绑定，代登记或续工时由登记负责人补绑。绑定回合不会把任务转给另一个负责人。
- `notes` 查全文，含未送达或截断意见。读完逐条用 `ack --digest "$digest"` 确认收件，填完整 digest。确认收件后仍要核实意见，返工交原执行者。
- `status` 查状态。交付前复查 `notes` 和 `pending_notes`，验收后 `finish`。
- `pause` 暂停，`resume` 恢复。机器重启后用 `start` 重启仍活动的巡检。
- `review_status=quota_paused` 也可能是临时限流。只有另有明确的额度耗尽证据，才按既有约定注明跳过，照常验证交付并结束巡检，不等候、重试或补审。原因未明时报告巡检未完成，由发起人接手必审项，独立工作继续。
- `retry_required` 时查原因，改动后自动评估，同版重试用 `retry`。SSH 临时读取失败会自动重试。

巡检直接查看增量差异。可复用核实过的证据，用户指定的独立评审仍按相应技能执行。参见[巡检配置与排障](../README.md#巡检配置与排障)。
