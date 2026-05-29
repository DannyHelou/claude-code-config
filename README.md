# claude-code-config

📌 **Purpose:** a personal reference for configuring [Claude Code](https://claude.com/claude-code)
permissions consistently across machines — so you never have to re-approve the
same tools in every new directory.

This repo is **documentation, not code.** There's nothing to install or run from
it. It exists so that when you set up Claude Code on a new machine, you have a
single source of truth for the global config that makes every Claude instance
behave the way you expect.

## What's here

| File | What it is |
|------|------------|
| [`CLAUDE_CODE_CONFIG.md`](./CLAUDE_CODE_CONFIG.md) | The full A–Z guide: how settings layering works, the global `settings.json` to use, the Windows PowerShell gotcha, step-by-step setup, and verification. |

## How to use it

**Setting up a new machine?**
1. Open [`CLAUDE_CODE_CONFIG.md`](./CLAUDE_CODE_CONFIG.md).
2. Copy the global config from §3 into `~/.claude/settings.json`
   (Windows: `C:\Users\<you>\.claude\settings.json`).
3. Restart Claude Code. Done — every directory now inherits those permissions.

**Want Claude to do it for you?** Paste the instruction in §5 of the guide into a
Claude Code session and it will set up the global config itself.

## When to update this repo

Edit the guide and commit whenever you change your standard config — e.g. you add
a new tool to the allow-list, narrow a permission, or add MCP/Skill grants. Keeping
it current is what makes it trustworthy to copy from on the next machine.

```bash
# after editing the guide
git add -A && git commit -m "Update config" && git push
```
