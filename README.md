# Super Mode for DeepSeek Harness

[中文](#中文) · [English](#english)

## 中文

为 DeepSeek Harness（DSH）提供的编码 Agent 预设。适合需要跨文件分析、架构讨论和分步执行的任务。预设包含角色指令与工具配置，实际表现取决于模型、任务和运行环境。

### 安装

克隆仓库后，将 `super-mode` 目录复制到 DSH 的 `.agent-presets` 目录中。

```bash
git clone https://github.com/liulei0803/dsh-super-mode-preset.git
cd dsh-super-mode-preset
```

默认目标为 `~/.dsh/.agent-presets/super-mode/`。如果设置了 `DSH_HOME`，则使用 `$DSH_HOME/.agent-presets/super-mode/`。Windows 下对应路径为 `%USERPROFILE%\.dsh\.agent-presets\super-mode\`。

也可以在克隆目录中运行安装脚本

- macOS / Linux：`bash install.sh`
- Windows PowerShell：`.\install.ps1`

安装完成后重启 DSH Desktop，在新会话的预设选择器中选择「超神模式」。若未出现，检查目标目录中是否包含 `preset.yml` 和 `agent.cordis.yml`，并确认 DSH 使用的主目录。

### 预设包含什么

- [preset.yml](super-mode/preset.yml) 定义预设名称和说明。
- [agent.cordis.yml](super-mode/agent.cordis.yml) 包含角色指令、工具和上下文配置。
- 指令要求先理解项目，再规划修改、验证结果并说明限制。

### 如何比较效果

选择同一个任务和模型，分别使用标准预设与本预设。记录完成时间、Token 用量、修改结果及验证情况。更多指令可能增加 Token 消耗，具体开销随任务变化。

### 反馈与许可

欢迎在 [Issues](https://github.com/liulei0803/dsh-super-mode-preset/issues) 分享使用体验。许可见 [LICENSE](LICENSE)。

## English

Super Mode is a coding agent preset for DeepSeek Harness. It supplies persona instructions and tool settings for tasks such as architecture analysis and changes across multiple files.

### Install

Clone the repository and run the installer from its root.

```bash
git clone https://github.com/liulei0803/dsh-super-mode-preset.git
cd dsh-super-mode-preset
```

- macOS / Linux: `bash install.sh`
- Windows PowerShell: `.\install.ps1`

The default destination is `~/.dsh/.agent-presets/super-mode/`. If `DSH_HOME` is set, the scripts use that directory as the root. Restart DSH Desktop and select the preset when creating a session.

### Evaluate

Run the same task with the same model under both presets. Compare completion time, token use and the quality of the changes. Results depend on the task and environment.

See the [preset definition](super-mode/preset.yml) and [agent configuration](super-mode/agent.cordis.yml). Report feedback in [Issues](https://github.com/liulei0803/dsh-super-mode-preset/issues). See [LICENSE](LICENSE) for terms.
