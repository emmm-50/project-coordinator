# project-coordinator

用于 Codex 的个人项目统筹 skill。用户只和一个主对话对齐阶段目标、模型和关键取舍；主对话按交付物安排执行对话，收取证据，组织原负责人返工。适用于多个项目，没有固定人员、对话数或模型配置。

## 安装

将仓库克隆到个人 skills 目录。以下命令适用于 Bash：

```sh
git clone https://github.com/emmm-50/project-coordinator.git "${CODEX_HOME:-$HOME/.codex}/skills/project-coordinator"
```

在 Codex 的新对话中显式调用 `$project-coordinator`。例如：

> 使用 $project-coordinator 推进这个项目。你是唯一主统筹，可以按模块创建执行对话，并让执行者在完成或阻塞时主动向本对话发回执。我们先约定各类新对话的模型、推理强度和本阶段完成条件。

启动之后，并行、串行、接续和换人都按模块依赖与上下文决定。新对话的模型与推理强度沿用用户和主对话的约定。用户可以随时调整后续派工的约定。

## 适用环境

主动跨对话回报和唤醒依赖宿主提供相应工具、权限和可用会话。skill 本身是工作说明，不会安装后台服务。进度中断时可用已有任务链接、提交和运行证据接续。仓库只包含通用说明与 UI 元数据。

[工作流程与派工、回执示例](SKILL.md) · [MIT License](LICENSE)
