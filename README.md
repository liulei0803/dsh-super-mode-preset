# 🚀 超神模式 - DSH Agent 预设

[English](#english) | [中文](#中文)

---

<a id="english"></a>
## 🌟 English

### Overview

**Super Mode** is an elite-tier agent preset for DeepSeek Harness (DSH) that transforms your coding agent into a principal-level engineer. It features enhanced reasoning capabilities, optimized context retention, and strengthened multi-agent collaboration.

### ✨ Key Features

- **Principal Engineer Persona**: First-principles thinking, systems-level awareness, proactive analysis
- **Full-Stack Mastery**: Deep expertise across TypeScript/Python/Rust/Go, React/Vue/Next.js, Docker/K8s, databases, and AI/ML
- **Enhanced Context Retention**: 2x compression threshold (16KB vs 8KB), preserving more conversation history
- **Strengthened Collaboration**: 128-round Ralph iterations (vs 64), better multi-agent coordination
- **Optimized Tool Configuration**: Larger instruction context (128KB vs 64KB), parallel task support

### 📊 Performance Comparison

| Feature | Standard Mode | Super Mode | Improvement |
|---------|---------------|------------|-------------|
| Instruction Context | 64KB | **128KB** | +100% |
| Compression Threshold | 8KB | **16KB** | +100% |
| Head Retention | 4KB | **8KB** | +100% |
| Tail Retention | 1KB | **4KB** | +300% |
| Ralph Iterations | 64 rounds | **128 rounds** | +100% |
| Persona Depth | Basic | **Principal Engineer** | ⭐⭐⭐ |

### 💰 Token Consumption

- **Per Request Overhead**: ~2,000-5,000 additional tokens (~20-30% more than standard)
- **Trade-off**: Higher token cost for stronger reasoning and better context memory
- **Best For**: Complex architecture design, large-scale refactoring, deep debugging, full-stack development

### 📦 Installation

#### One-Click Install (Recommended)

**macOS / Linux:**
```bash
curl -fsSL https://raw.githubusercontent.com/liulei0803/dsh-super-mode-preset/main/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/liulei0803/dsh-super-mode-preset/main/install.ps1 | iex
```

#### Manual Installation

1. Download or clone this repository:
   ```bash
   git clone https://github.com/liulei0803/dsh-super-mode-preset.git
   cd dsh-super-mode-preset
   ```

2. Copy the `super-mode` directory to your DSH presets folder:
   - **Windows**: `%USERPROFILE%\.dsh\.agent-presets\super-mode\` (or `%DSH_HOME%\.agent-presets\super-mode\` if set)
   - **macOS/Linux**: `~/.dsh/.agent-presets/super-mode/` (or `$DSH_HOME/.agent-presets/super-mode/` if set)
   
   > **Note**: The preset root directory is determined by the `DSH_HOME` environment variable. If not set, it defaults to `~/.dsh`. Some installations may use different paths like `~/.config/dsh-desktop-dev/harness`.

3. Restart DSH Desktop

4. Select "超神模式" (Super Mode) from the preset selector when creating a new session

### 🎯 Use Cases

- 🔥 Complex architecture design and refactoring
- 🔥 Large-scale changes across multiple files
- 🔥 Deep reasoning for difficult bugs
- 🔥 Full-stack feature development (frontend + backend + infrastructure)
- 🔥 Performance optimization and system tuning
- 🔥 Parallel processing of multiple independent tasks

### 📝 License

MIT License - see [LICENSE](LICENSE) file for details

---

<a id="中文"></a>
## 🌟 中文

### 概述

**超神模式** 是 DeepSeek Harness (DSH) 的终极增强 Agent 预设，将你的编码 Agent 转变为首席工程师级别。具备深度推理能力、优化的上下文保持策略和强化的多代理协作。

### ✨ 核心特性

- **首席工程师人设**：第一性原理思维、系统级感知、主动分析能力
- **全栈精通**：深度掌握 TypeScript/Python/Rust/Go、React/Vue/Next.js、Docker/K8s、数据库和 AI/ML
- **增强上下文保持**：2 倍压缩阈值（16KB vs 8KB），保留更多对话历史
- **强化协作能力**：128 轮 Ralph 迭代（vs 64），更好的多代理协调
- **优化工具配置**：更大的指令上下文（128KB vs 64KB），支持并行任务

### 📊 性能对比

| 特性 | 标准模式 | 超神模式 | 提升 |
|------|---------|---------|------|
| 指令上下文 | 64KB | **128KB** | +100% |
| 压缩阈值 | 8KB | **16KB** | +100% |
| 头部保留 | 4KB | **8KB** | +100% |
| 尾部保留 | 1KB | **4KB** | +300% |
| Ralph 迭代 | 64 轮 | **128 轮** | +100% |
| 人设深度 | 基础 | **首席工程师** | ⭐⭐⭐ |

### 💰 Token 消耗

- **每轮请求额外开销**：~2,000-5,000 tokens（比标准模式多 ~20-30%）
- **权衡**：更高的 token 成本，换来更强的推理和上下文记忆
- **适用场景**：复杂架构设计、大规模重构、深度调试、全栈开发

### 📦 安装方法

#### 一键安装（推荐）

**macOS / Linux:**
```bash
curl -fsSL https://raw.githubusercontent.com/liulei0803/dsh-super-mode-preset/main/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/liulei0803/dsh-super-mode-preset/main/install.ps1 | iex
```

#### 手动安装

1. 下载或克隆本仓库：
   ```bash
   git clone https://github.com/liulei0803/dsh-super-mode-preset.git
   cd dsh-super-mode-preset
   ```

2. 将 `super-mode` 目录复制到 DSH 预设文件夹：
   - **Windows**: `%USERPROFILE%\.dsh\.agent-presets\super-mode\`（或 `%DSH_HOME%\.agent-presets\super-mode\` 如果设置了）
   - **macOS/Linux**: `~/.dsh/.agent-presets/super-mode/`（或 `$DSH_HOME/.agent-presets/super-mode/` 如果设置了）
   
   > **注意**：预设根目录由 `DSH_HOME` 环境变量决定。如果未设置，默认为 `~/.dsh`。某些安装可能使用不同路径，如 `~/.config/dsh-desktop-dev/harness`。

3. 重启 DSH Desktop

4. 创建新会话时，在预设选择器中选择「超神模式」

### 🎯 适用场景

- 🔥 复杂架构设计和重构
- 🔥 跨多文件的大规模改动
- 🔥 需要深度推理的疑难 bug
- 🔥 全栈功能开发（前端 + 后端 + 基础设施）
- 🔥 性能优化和系统调优
- 🔥 并行处理多个独立任务

### 📝 许可证

MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 Credits

Created for the DeepSeek Harness community. Built with ❤️ for developers who demand excellence.

为 DeepSeek Harness 社区创建。为追求卓越的开发者用心打造。
