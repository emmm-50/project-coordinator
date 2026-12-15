# 长任务巡检

1 级明确用户授权发送给 Google 的目标、仓库和文件，协调归属。原 2 级用正式对话 ID 在有 `agy` 的本机登记，采集基线并启动巡检。

```bash
w="$HOME/.codex/skills/project-coordinator/scripts/watchdog.py"
python3 "$w" register --task "$task" --owner "$thread_id" \
  --goal "$goal" --repo "$repo" --ssh-host "$ssh_host" --path "$file"
```

天玑用实际 Git 根目录和同一 SSH 别名，本机省略 `--ssh-host`。每个文件一个相对路径 `--path`，可尚未创建。

后续用 `python3 "$w" <命令> --task "$task"`。

- `bind` 绑定当前回合。原 2 级亲自登记时 hook 自动绑定，代登记或续工时由原 2 级补绑。
- `notes` 查全文，含未送达或截断意见。读完逐条用 `python3 "$w" ack --task "$task" --digest "$digest"` 确认收件，填完整 digest。意见仍须核实，交原实现者处理。
- `status` 查状态。交付前复查 `notes` 和 `pending_notes`，验收后 `finish`。

## 恢复

- `pause` 暂停，`resume` 恢复。机器重启后用 `start` 重启仍活动的巡检。
- `review_status=quota_paused` 也可能是临时限流。确认 Gemini 额度用尽时注明跳过，照常验证交付并结束巡检，不等候、重试或补审。其他暂停由发起人接手必审项，独立工作继续。
- `retry_required` 时查原因，改动后自动评估，同版重试用 `retry`。SSH 临时读取失败会自动重试。

[安装与排障](../README.md#巡检配置与排障)
