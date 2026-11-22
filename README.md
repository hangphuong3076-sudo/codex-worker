<div align="center">

# codex-worker

**让任意宿主 AI Agent（Claude Code、Antigravity、Cursor、Gemini CLI 等）干净、可控地把重开发与独立代码审查委派给本地 Codex CLI。**

*日志隔离防上下文爆炸 · 实现 → 独立 Review → Resume 闭环 · 多 Worktree 单层并行 · 零第三方依赖。*

<p>
  <img src="https://img.shields.io/badge/Skill-Agent%20Skills%20Standard-2563EB?style=flat-square" alt="Agent Skills Standard">
  <img src="https://img.shields.io/badge/Worker-Codex%20CLI-10B981?style=flat-square" alt="Codex CLI">
  <img src="https://img.shields.io/badge/Dependencies-Zero-0EA5E9?style=flat-square" alt="Zero Dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License"></a>
</p>

<p>
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

</div>

---

## 为什么需要 `codex-worker`？

很多人在 Claude Code 或 Antigravity 里直接让宿主 Agent 调 `codex exec`，常常会踩进几个高频坑：

| 直接手写 `codex exec` 的痛点 | `codex-worker` 的做法 |
| :--- | :--- |
| Worker 冗长的过程日志直接刷进宿主上下文，几轮就把上下文窗口吃爆 | **独立临时目录 + 日志分流**：全量输出重定向到 `$d/run.log`，成功后宿主**只读** `-o "$d/out.md"`，失败时才看日志尾部 |
| 继承了用户本机的全局 MCP、插件、`notify` 钩子或默认超重模型，拖慢甚至报错 | **默认 `--ignore-user-config`**：隔离无关全局插件/MCP 与默认模型覆盖，同时保留 `CODEX_HOME` 登录鉴权 |
| 并发跑多个任务时靠 `--last` 续跑串会话，或在超时后重复起第二个写入进程把代码写花 | **精确 UUID 捕获 + 超时不双写**：从日志提取 `session id`，禁止并发 `--last`；宿主等待超时先核查进程生死再决定 `resume` 或重试 |
| 忘记 `codex exec review` 的参数位置与互斥规则（`-C` 必须放子命令前、`--base` 与自定义 prompt 互斥） | **固化实测可用的命令模板**：覆盖普通任务、只读方案批判、`review --base`、`resume` 与 `fork` |
| 不经确认就擅自切高消耗速度档位或乱动 git 分支 | **单会话首次确认 + 灵活停靠点**：首次提议时一行确认模型/推理档次/速度，同会话复用；按任务声明停在未提交 diff、分支提交还是 PR |

---

## 安装

前提：本机已安装并登录 [`codex`](https://github.com/openai/codex) CLI。

### 通过 Skills CLI 安装（推荐）

```bash
npx -y skills add tt-a1i/codex-worker
```

可按需指定全局安装或目标 Agent：

```bash
# 全局安装到所有已检测 Agent
npx -y skills add tt-a1i/codex-worker -g

# 仅安装到 Claude Code
npx -y skills add tt-a1i/codex-worker -g -a claude-code
```

### 手动安装

克隆仓库并将目录软链到你的 Agent Skills 目录（例如 `~/.claude/skills/codex-worker` 或 `~/.gemini/config/skills/codex-worker`）。

---

## 核心工作流

### 1. 宿主编排 + Codex 独立执行
- 范围清晰、改动轻量的小修由宿主直接改；
- 迭代式「编码-测试-修复」闭环、批量 PR/Review 意见处理、多 `git worktree` 并行批次，交由 `codex exec` 独立跑完验证。

### 2. 实现 → 独立 Review → `resume` 定点复修
1. **实现**：在工作区或独立 `git worktree` 中通过 `codex exec` 完成开发与测试，提取 `session id`。
2. **独立评审**：新开全新会话执行 `codex exec -C "$repo" ... review --base "$base"`（避免带着实现时的先入为主偏见）。
3. **恢复修复**：仅将核实属实的发现喂回原会话 `codex exec -C "$repo" ... resume "$sid" -`，复用完整上下文定点修复并重测。

### 3. 只读方案 / 架构批判
`codex exec review` 只检查 Git diff；做方案或架构评审时，使用普通 `codex exec` 的只读模式，让 Codex 对照真实代码库逐条核验方案假设。

---

## 模型、推理与速度说明

Skill 内置了便于开箱参考的默认档位（如日常执行 `medium` 推理 + 标准速度 `default`，复杂审查按需升 `high` / `xhigh` 或切深度模型）。不同账号与 CLI 版本的可用模型和速度档位可能不同，首次使用前可运行以下命令核对本机实际目录：

```bash
codex debug models
```

---

## 安全与权限边界

本 Skill 面向**用户本机可信仓库**的自动化编排，默认命令包含 `--dangerously-bypass-approvals-and-sandbox` 以避免非交互后台任务卡在审批提示上。

- **处理不可信仓库**或希望保留沙箱隔离时，请将 `--dangerously-bypass-approvals-and-sandbox` 替换为 `-s workspace-write`（仅允许写工作区）或 `-s read-only`（只读评审）。
- 始终在 Prompt 中明确工作区边界与 git 停靠点，避免误改无关分支或共享主干。

---

## 相关项目

- [**qoder-worker**](https://github.com/tt-a1i/qoder-worker)：同架构的 Qoder CLI (`qodercli`) 委派 Skill，适合与 `codex-worker` 搭配做异构模型交叉 Review（DeepSeek、Qwen、Kimi、GLM、Ultimate 等）。
- [**pickup**](https://github.com/tt-a1i/pickup)：跨工具、跨目录查找与分级阅读本地 AI Agent 会话历史。

---

## 协议

[MIT](LICENSE)
