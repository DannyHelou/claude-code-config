# Claude Code Config — New Machine Setup

A reference for getting Claude Code permissions configured correctly on a fresh
machine, so you don't have to re-approve the same tools in every directory.

---

## 1. How settings layering works (the mental model)

Claude Code reads settings from three files and **merges** them, in this order
(later layers add on top of earlier ones — they do **not** replace):

```
~/.claude/settings.json          (user / GLOBAL — applies in EVERY directory)
   ↓ merges with
<repo>/.claude/settings.json     (project — committed, shared with a team)
   ↓ merges with
<repo>/.claude/settings.local.json   (local — personal, git-ignored)
```

Key facts:

- The global file is **not** copied into each directory. It is read live by every
  Claude instance, anywhere. Configure it once, it applies everywhere.
- `permissions.allow` arrays **union** across layers. A project/local file never
  erases your global allow-list — it only adds to it.
- When you click **"Yes, and don't ask again"** on a prompt, Claude writes that
  rule into the **project's `settings.local.json`**, *not* the global file. That
  approval therefore does **not** follow you to other directories.

---

## 2. The gotcha that causes "why am I re-approving everything?"

On **Windows**, shell commands run through the **`PowerShell`** tool, not `Bash`.
If your global allow-list only grants `Bash`, every PowerShell command keeps
prompting — and each "don't ask again" gets saved into the local repo file, which
doesn't carry over to new directories. It *feels* like the global config got wiped,
but really those approvals only ever lived locally.

**Fix:** make sure the global allow-list grants the shell tool your OS actually uses
(`PowerShell` on Windows, `Bash` on macOS/Linux). Listing both is harmless.

---

## 3. The global config to drop on a new machine

Put this at `~/.claude/settings.json`
(Windows: `C:\Users\<you>\.claude\settings.json`):

```json
{
  "permissions": {
    "allow": [
      "Bash",
      "PowerShell",
      "Read",
      "Edit",
      "Write",
      "WebFetch",
      "Grep",
      "Glob",
      "LS",
      "MultiEdit",
      "NotebookRead",
      "NotebookEdit",
      "TodoRead",
      "TodoWrite",
      "WebSearch"
    ]
  },
  "theme": "dark-ansi",
  "forceLoginMethod": "claudeai"
}
```

> **Breadth note:** bare tool names like `"Bash"` / `"PowerShell"` allow *every*
> invocation with no prompt, including destructive ones
> (`rm -rf`, `Remove-Item -Recurse -Force`). To scope them instead, replace the bare
> name with prefixes, e.g. `"PowerShell(git *)"`, `"PowerShell(Get-* *)"`,
> `"Bash(npm *)"`.

---

## 4. Step-by-step on a new machine

1. Install Claude Code and sign in (`claude`, then follow the login flow).
2. Create the global settings file:
   - Windows (PowerShell):
     ```powershell
     New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude" | Out-Null
     ```
     then create `$env:USERPROFILE\.claude\settings.json` with the JSON from §3.
   - macOS/Linux:
     ```bash
     mkdir -p ~/.claude
     ```
     then create `~/.claude/settings.json` with the JSON from §3.
3. Restart any open Claude session (settings are read at startup).
4. Done — every directory now inherits these permissions by default.

---

## 5. Instruction (paste this to Claude Code to do it for you)

> Set up my **global** Claude Code permissions. Edit `~/.claude/settings.json`
> (create it if missing, merge — don't overwrite existing keys) so the
> `permissions.allow` array contains: `Bash`, `PowerShell`, `Read`, `Edit`,
> `Write`, `WebFetch`, `Grep`, `Glob`, `LS`, `MultiEdit`, `NotebookRead`,
> `NotebookEdit`, `TodoRead`, `TodoWrite`, `WebSearch`. This is the user-level
> file so it applies in every directory by default. Confirm what changed.

---

## 6. Verify it worked

- Open Claude Code in a brand-new directory (one with no `.claude/` folder).
- Run a shell command and confirm it executes without a permission prompt.
- If you're still prompted: check that the tool being asked about is in the
  global allow-list (Windows commands need `PowerShell`, not just `Bash`), and
  that `~/.claude/settings.json` is valid JSON — a malformed file is silently
  ignored.

---

## 7. Notes

- A separate **"Do you trust the files in this folder?"** dialog appears once per
  new directory. That is a trust gate, not a permission rule — the allow-list
  doesn't suppress it.
- MCP tools (Gmail, Drive, etc.) and `Skill(...)` invocations are **not** covered
  by the core tool allow-list above; add explicit entries if you want those to run
  without prompting too.
- Edit settings with the `/config` command or the `update-config` skill, or just
  hand-edit the JSON.
