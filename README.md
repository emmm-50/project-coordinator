# project-coordinator

用于 Codex 桌面端的个人项目统筹 skill。用户和主对话先确认一次任务单，主对话按模块安排执行对话，跟进返工并验收阶段成果。

## 安装

将仓库克隆到个人 skills 目录。以下命令适用于 Bash：

```sh
git clone https://github.com/emmm-50/project-coordinator.git "${CODEX_HOME:-$HOME/.codex}/skills/project-coordinator"
```

## 生效范围

安装到用户目录后，同一 Codex 用户的各个项目均可使用。技能保留显式调用，在需要统筹的对话中点名 `$project-coordinator`。普通开发对话不自动进入统筹流程。

> 使用 $project-coordinator 统筹这个项目。先和我确认任务单，我同意后请为清单内模块开对话、派工、答疑和返工。我允许它们就交付或卡点回报本对话。

各模块共用项目现有工作区。新建项目对话和原生子 Agent 的模型及推理档位统一遵循本机全局 `AGENTS.md`。仓库不分发个人模型配置、外部送审授权或凭据。SSH 远端不会因此自动安装技能。

## 适用环境

模块负责人在自己的对话里完成入口验证、适用的审查和返工，再向主对话交件。主对话通过 Codex 桌面端的跨对话工具跟进，负责最后的集成验收。进度中断时可用已有对话链接、提交和运行结果接续。

独立审查按需使用另行配置的 `gemini-code-review`。可选的[长任务巡检](references/watchdog.md)依赖本机 Python 3.10+、Linux、Git 和已配置的 `agy`。安装技能不会自动注册 hook 或启动送审。只有用户授权并登记的任务才会将目标和指定文件的差异发送给 Google。用户级 hook 可跨项目收件，意见仅回到绑定的负责人对话。

[项目统筹工作流程](SKILL.md) · [MIT License](LICENSE)
