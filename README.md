# project-coordinator

用于 Codex 桌面端的个人项目统筹 skill。用户和主对话先确认一次任务单，主对话按模块安排执行对话，跟进返工并验收阶段成果。

## 安装

将仓库克隆到个人 skills 目录。以下命令适用于 Bash：

```sh
git clone https://github.com/emmm-50/project-coordinator.git "${CODEX_HOME:-$HOME/.codex}/skills/project-coordinator"
```

在你指定的经理对话中显式调用 `$project-coordinator`。

> 使用 $project-coordinator 统筹这个项目。先和我确认任务单，我同意后请为清单内模块开对话、派工、答疑和返工。我允许它们就交付或卡点回报本对话。

各模块共用项目现有工作区。独立执行对话按技能约定选档，原生子 Agent 的模型和推理强度遵循全局 `AGENTS.md`。

## 适用环境

模块负责人在自己的对话里完成入口验证、Gemini 审查和返工，再向主对话交件。主对话通过 Codex 桌面端的跨对话工具跟进，负责最后的集成验收。进度中断时可用已有对话链接、提交和运行结果接续。

[项目统筹工作流程](SKILL.md) · [MIT License](LICENSE)
