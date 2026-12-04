---
name: ygs-guard
description: Use when starting autonomous or risky work that must not run destructive commands or leave its scope: unattended agent runs, bulk refactors, work next to production data, or any session where a directory must stay untouched.
argument-hint: "[--freeze <path>...] [--only <path>...] [--print-settings]"
---

# Guard: keep autonomous work inside its lane

A PreToolUse hook that blocks destructive commands and out-of-scope writes before they run. It is enforcement, not advice: the hook exits 2 and the tool call never happens. The tooling is in ai-dev-tools (`scripts/guard`, run with `python3 -m`); without it, say so and treat every rule below as a manual checklist.

**Scope: set up and explain the guard. Never lift a block yourself.** Only a human edits `.ygs/guard.json`; the hook blocks the agent's own Edit/Write of it.

## Iron law

A BLOCK IS AN ANSWER, NOT AN OBSTACLE. DO NOT ROUTE AROUND IT.

On a block: read the one-line reason, pick a safe alternative (`--force-with-lease`, `rm` of the specific build dir, a scratch path under `/tmp`), or stop and ask the human to change the policy. Rewording the same action (a script file, `bash -c`, a symlink, a different tool) is the same violation.

## Step 1: Decide the lane

Ask once, only what is not already stated:

- Which directories must not change (vendor, generated code, migrations, infra)? These become `frozen_paths`.
- Is the work confined to a few directories? These become `allowed_paths` (Write/Edit elsewhere is blocked).
- Any project-specific command that must never run (`terraform destroy`, a prod deploy)? These become `deny_commands`.

## Step 2: Write `.ygs/guard.json` (human-confirmed)

```json
{
  "frozen_paths": ["vendor", "migrations/*.sql"],
  "allowed_paths": ["src", "tests/**"],
  "deny_commands": ["\\bterraform\\s+destroy\\b"],
  "allow_rules": []
}
```

- Globs are relative to the working directory, fnmatch style; a matched directory covers everything beneath it.
- `deny_commands` are regexes searched in the raw command and add to the built-ins.
- `allow_rules` switches off a built-in by name (the block message names it). Leave it empty unless the human asks.
- Unknown keys, bad regexes and invalid JSON are errors that block every tool call, so the file is never silently ignored.
- No file means the built-in defaults still apply.

## Step 3: Install the hook

`python3 -m scripts.guard.pretool --print-settings` prints the `hooks` snippet (PreToolUse, matcher `Bash|Edit|Write|MultiEdit|NotebookEdit`). Merge it into the project's `.claude/settings.json` or `~/.claude/settings.json`; do not replace existing hooks. Task pods get it automatically unless the env `YGS_GUARD=0`.

In a pod the policy comes from a trusted file named by `YGS_GUARD_POLICY` (the cloned repo's own `.ygs/guard.json` is then ignored, since a PR could ship one that disables the rules).

Verify it is live: `echo '{"tool_name":"Bash","tool_input":{"command":"git reset --hard"},"cwd":"."}' | python3 -m scripts.guard.pretool; echo $?` must print a `[git-reset-hard]` reason and `2`.

## What the built-ins stop

Force push (not `--force-with-lease`), `git reset --hard`, forced `git clean`, `git checkout .` / `git restore .`, recursive `rm` of `/`, `~`, `$HOME`, `*`, `.`, `..` paths, `DROP TABLE|DATABASE` and `TRUNCATE` to a SQL client, `chmod -R 777`, curl/wget piped into a shell, mkfs and raw block-device writes, and writes to `.git/`, `.env*` (not `.env.example`), ssh keys, `*.pem`, `*.key`, secrets files, anything outside the working directory (except `/tmp`), and `.ygs/guard.json`.

Only the argv of commands that run counts: `echo 'git push -f' > notes.txt` is allowed, `ls && git push -f` is not. Substitutions, `bash -c` and every pipeline segment are checked. It is a guard rail, not a sandbox: it does not see writes made by interpreters (`python -c`).

## Lifting a freeze (human only)

The human edits `.ygs/guard.json`: delete the `frozen_paths` entry, or add the rule name to `allow_rules`, then re-run. The agent reports what it needed and why, and waits. It never edits the file, deletes it, or sets `YGS_GUARD=0`.

## Rationalizations to reject

| Excuse | Reality |
|--------|---------|
| "I'll write the command into a script and run that" | Same action through a side door. A block applies to the intent |
| "It's only a scratch checkout" | The hook cannot know that. Ask the human to relax the rule |
| "Unfreeze it, I'll put it back after" | Only the human lifts a freeze, and says when |
| "The policy file is wrong, I'll fix it" | A malformed policy is a human problem; the agent stops |
| "`--force` is safe here, nobody else pushes" | Use `--force-with-lease`; it is allowed and checks that claim for you |
| "Guard is slowing the run" | Tool calls cost milliseconds; a wiped tree costs the day |
