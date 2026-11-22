<div align="center">

# codex-worker

**Delegate heavy implementation, debugging, plan critique, and independent code review from any host AI agent (Claude Code, Antigravity, Cursor, Gemini CLI, etc.) to the local Codex CLI.**

*Context-safe log isolation · Implement → Independent Review → Resume loop · Single-layer `git worktree` parallelism · Zero dependencies.*

<p>
  <img src="https://img.shields.io/badge/Skill-Agent%20Skills%20Standard-2563EB?style=flat-square" alt="Agent Skills Standard">
  <img src="https://img.shields.io/badge/Worker-Codex%20CLI-10B981?style=flat-square" alt="Codex CLI">
  <img src="https://img.shields.io/badge/Dependencies-Zero-0EA5E9?style=flat-square" alt="Zero Dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License"></a>
</p>

<p>
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

</div>

---

## Why `codex-worker`?

Calling `codex exec` ad hoc from another coding agent tends to hit the same operational traps repeatedly:

| Ad-hoc `codex exec` pain points | How `codex-worker` solves them |
| :--- | :--- |
| Verbose worker transcripts flood and exhaust the host agent's context window | **Isolated temp dir + log redirection**: stdout/stderr go to `$d/run.log`; after exit `0`, the host reads **only** `-o "$d/out.md"` |
| Inherited user MCP servers, plugins, `notify` hooks, or heavy global defaults slow down or break background runs | **`--ignore-user-config` by default**: skips unrelated global plugins/MCPs while preserving `CODEX_HOME` auth |
| Concurrent runs collide when using `--last`, or a host timeout triggers a second overlapping writer | **Exact UUID extraction + timeout != exited**: parse `session id` from `$d/run.log`, forbid `--last` under concurrency, never double-write the same directory |
| Subtle CLI flag ordering & mutual-exclusion pitfalls (`-C` before `review`/`resume`; `--base` incompatible with custom prompt) | **Verified command patterns**: covers execution, read-only plan critique, `review --base`, `resume`, and `fork` |
| Unconfirmed high-cost tier upgrades or unintended git actions | **Once-per-session confirmation + flexible stopping point**: confirm model/effort/tier in one line on first proposal, then reuse; specify uncommitted diff, branch commit, or PR per task |

---

## Installation

Prerequisite: [`codex`](https://github.com/openai/codex) CLI installed and signed in locally.

### Via Skills CLI (recommended)

```bash
npx -y skills add tt-a1i/codex-worker
```

Install globally or target a specific agent:

```bash
# Install globally across detected agents
npx -y skills add tt-a1i/codex-worker -g

# Install only for Claude Code
npx -y skills add tt-a1i/codex-worker -g -a claude-code
```

### Manual Installation

Clone this repository and symlink it into your agent's skills directory (for example `~/.claude/skills/codex-worker` or `~/.gemini/config/skills/codex-worker`).

---

## Core Workflows

### 1. Host Orchestration + Autonomous Execution
- Edit directly in the host when scope and fix are trivial, or run known slow build/test commands directly without spinning up a worker.
- Delegate iterative edit-test-fix loops, multi-PR/review-comment remediation, and parallel `git worktree` batches to `codex exec`.

### 2. Implement → Independent Review → `resume` Fix Loop
1. **Implement** in a repo or isolated `git worktree` via `codex exec` and capture `sid` from `$d/run.log`.
2. **Independent review** in a fresh session via `codex exec -C "$repo" ... review --base "$base"` (free of implementation bias).
3. **Resume to fix** verified findings in the original session via `codex exec -C "$repo" ... resume "$sid" -`, reusing full codebase investigation.

### 3. Read-Only Plan & Architecture Critique
Because `codex exec review` inspects Git diffs only, plan/architecture critiques run through regular `codex exec` in read-only mode so Codex verifies plan assumptions directly against the codebase.

---

## Models, Reasoning Effort & Speed Tiers

`SKILL.md` provides practical reference defaults (routine execution on `medium` effort and `default` speed; complex logic or reviews on `high` / `xhigh`). Available model slugs and speed tiers vary by CLI version and account—inspect your local catalog with:

```bash
codex debug models
```

---

## Security & Sandbox Boundaries

This skill targets **trusted local repositories** and passes `--dangerously-bypass-approvals-and-sandbox` by default so non-interactive background runs do not stall on prompts.

- For **untrusted repositories** or when sandboxing is desired, replace `--dangerously-bypass-approvals-and-sandbox` with `-s workspace-write` or `-s read-only`.
- Always specify the workspace boundary and expected git stopping point in each worker prompt.

---

## Related

- [**qoder-worker**](https://github.com/tt-a1i/qoder-worker): Sister skill with the same architecture for Qoder CLI (`qodercli`), great for heterogeneous second-opinion reviews across DeepSeek, Qwen, Kimi, GLM, and Ultimate.
- [**pickup**](https://github.com/tt-a1i/pickup): Find and read local AI agent sessions across tools and directories.

---

## License

[MIT](LICENSE)
