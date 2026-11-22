---
name: codex-worker
description: >-
  Delegate repository implementation, debugging, plan/architecture critique, or
  independent code review to the local Codex CLI from any host agent (Claude
  Code, Antigravity, etc.). Use when the user asks for Codex or when a task
  materially benefits from an autonomous edit-verify loop, parallel isolated git
  worktrees, or a fresh second-opinion review of a design plan or diff.
---

# Codex Worker

## 1. Delegation & First-Use Confirmation

- **When to delegate**: use Codex for iterative edit-test-fix loops, batch PR/review remediation, parallel `git worktree` streams, or independent plan critique / code review. Edit directly when scope and fix are already clear; if you only need to run a known slow build/test command, run it directly in the host instead of spinning up a Codex worker.
- **First-use confirmation (once per session)**:
  - If **proposing** Codex yourself, confirm in one line: model (example defaults: `gpt-6.2-sol` for routine execution; `gpt-6.2-astra` for hard architecture/plan critique, deep debugging, or high-stakes review — verify available slugs/tiers on the user's machine with `codex debug models`), `model_reasoning_effort` (`medium` default; `high` / `xhigh` for complex logic or plan/code review), and `service_tier` (`default`; optional `fast`, or `ultrafast` where supported). "ok / 可以" accepts defaults.
  - If the **user already asked for Codex**, apply any options they named plus defaults without a questionnaire (only clarify if model choice is ambiguous on high-stakes work). Reuse agreed settings across the session unless upgrading cost tier.
- **Default runtime flags (trusted local repos only)**: pass `--dangerously-bypass-approvals-and-sandbox` (no approval prompts; for untrusted repos or when sandboxing is requested, replace it with `-s workspace-write` or `-s read-only`) and `--ignore-user-config` (skips inherited user MCP servers, plugins, `notify` hooks, and global model/effort defaults while keeping `CODEX_HOME` auth; omit `--ignore-user-config` only if the task explicitly needs a user MCP).

## 2. Core Commands

Isolate every run in `d=$(mktemp -d /tmp/codex.XXXXXX)` and redirect output to `"$d/run.log"` so verbose worker logs never flood the host's context window. After exit `0`, read **only** `"$d/out.md"` (inspect `tail -n 40 "$d/run.log"` only on failure).

### Execute Task
```bash
d=$(mktemp -d /tmp/codex.XXXXXX)
codex exec -C "$repo" --ignore-user-config --dangerously-bypass-approvals-and-sandbox \
  -m "$model" -c model_reasoning_effort="$effort" -c service_tier="$tier" \
  -o "$d/out.md" - > "$d/run.log" 2>&1 <<'EOF'
<goal, known repro/errors/paths from host, and expected git stopping point>
EOF
```
- Add `--skip-git-repo-check` only when `$repo` is not inside a Git repo.
- Grab UUID for follow-ups: `sid=$(sed -n 's/^session id: //p' "$d/run.log" | head -n1)` (never use `--last` under concurrency).
- **Plan / architecture critique**: use regular `codex exec` (not `exec review`, which only inspects Git diffs) in read-only mode so Codex verifies plan assumptions against the real codebase.

### Optional: Independent Review & Resume
Place `-C "$repo"` **before** `review` / `resume`:
```bash
# Fresh review: prefer --base "$base" (or --commit "$sha"); use --uncommitted only on a clean task-owned tree.
# (--base / --commit / --uncommitted cannot be combined with a custom [PROMPT]; use `review - <<'EOF'` without them for custom instructions.)
codex exec -C "$repo" --ignore-user-config --dangerously-bypass-approvals-and-sandbox \
  -m "$model" -c model_reasoning_effort=high -c service_tier="$tier" \
  -o "$d/review.md" review --base "$base" > "$d/review.log" 2>&1

# Resume original session (`"$sid"` must precede `-`):
codex exec -C "$repo" --ignore-user-config --dangerously-bypass-approvals-and-sandbox \
  -m "$model" -c model_reasoning_effort="$effort" -c service_tier="$tier" \
  -o "$d/fix.md" resume "$sid" - > "$d/fix.log" 2>&1 <<'EOF'
<verified findings to fix and re-test>
EOF
```

## 3. High-Leverage Guardrails

- **Session reuse (`resume` vs. `fork` vs. fresh `exec`)**: `resume "$sid"` when continuing the same task whose prior investigation still holds (e.g., fixing review findings or a test failure—tell Codex to re-read files if edited externally). `fork "$sid"` (in separate worktrees if editing) to branch two approaches off one expensive investigation. Start a **fresh `exec`** for independent tasks, independent reviews, or whenever a short handoff beats re-billing a bloated transcript on every model request.
- **Context handoff & flexible git boundary**: a fresh `exec` cannot see host chat history—pass failing commands, key errors, relevant paths, and ruled-out causes so the worker doesn't re-investigate, let it read repo docs itself, require one-shot non-interactive test commands (e.g., `vitest run`), and state where to stop (uncommitted diff vs. branch commit vs. PR).
- **Timeout != exited (never double-write)**: if a host wait times out, check whether the background process/task is still alive before acting. Never launch a second full-access worker in the same directory while the first is still running; once exited, inspect `git status`/`diff` and decide whether to `resume` or retry.
- **Single-layer parallelism & worktrees**: when running parallel streams, the host splits `git worktree` checkouts **outside** the main repo root (don't tell each worker to also fan out internal subagents). Group changes that touch shared generated artifacts (bundles, archives, lockfiles) into one batch; after landing an earlier batch, rebase the next batch, **rebuild shared artifacts, and re-run affected tests** before landing, then remove temporary worktrees and `$d` dirs.
