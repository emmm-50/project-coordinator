# project-coordinator

Codex 桌面端的[项目统筹技能](SKILL.md)。按阶段和模块分派独立对话，在共用工作区完成开发、返工和集成验收。

```sh
git clone https://github.com/emmm-50/project-coordinator.git "${CODEX_HOME:-$HOME/.codex}/skills/project-coordinator"
```

安装后同一用户可跨项目显式调用。SSH 远端不随之安装。模型和档位由本机全局 `AGENTS.md` 指定，独立审查另配 `gemini-code-review`。仓库不含个人配置、外发授权或凭据。

> 用 $project-coordinator 统筹。先确认任务单，我同意后为清单内模块建聊、派工、答疑和返工。允许这些对话向本对话回报交付或卡点。

## 巡检配置与排障

[可选巡检](references/watchdog.md)需要本机 Linux、Python 3.10+、Git 和 `agy`。安装不会注册 hook 或送审。登记后只读采集授权文件（含远端及子 Agent 改动），通过 Neon Low 的 plan 模式向 Google 发送目标和增量差异，不发聊天记录。巡检直接看差异，不能代替盲审。

- 将[四项 hook](hooks/watchdog.example.json)合并到用户级 `~/.codex/hooks.json` 或项目级 `.codex/hooks.json`，只选一处，保留原处理器。迁移后按提示重新信任。无 hook 可用 `notes`。
- 仅向绑定的原模块负责人投递。未确认意见每回合最多提示一次。`emitted_at` 记录写出，`acknowledged_at` 记录确认，`pending_notes` 统计未确认数。
- `construction` 独立记录施工状态。仅匹配目标会话和回合的 App Server 最终额度错误可通过标准输入交给 `watchdog.py record-error --task "$task"`，传原始 `error` 通知。未自动订阅，不能从账号限额或文件未变推断停工。
- 日志在 `~/.local/state/codex-watchdog/worker.log`。自定义目录时各进程须共用 `CODEX_WATCHDOG_STATE`。

[MIT License](LICENSE)
