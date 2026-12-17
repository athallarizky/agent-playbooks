# Obsidian Valet

> Operate an Obsidian vault through the Obsidian CLI from any agent session — without opening windows or stealing focus. Built for agents whose only reach into the machine is computer-use (GUI) tooling, where launching a terminal is disruptive and fragile.

## Trigger

The user will say things like:
- "Add this note to my Obsidian vault"
- "Update my daily note / append a task to today"
- "Check my vault for X" / "Search Obsidian for..."
- "The Obsidian command opened Terminal and stole my focus"
- "Drive Obsidian from the background"

## The core facts

1. **The CLI ships inside the Obsidian app binary** — no separate install. Resolve its location for the platform (standard macOS install: `/Applications/Obsidian.app/Contents/MacOS/obsidian`) and confirm with a `help` call before anything else.
2. **The CLI talks to the *running* Obsidian instance.** If Obsidian is not open, commands hang or fail — there is no standalone daemon.
3. **Any call made through a terminal window steals focus.** The headless channel: AppleScript `do shell script`, which returns stdout as a plain string — no window, no focus change, no pointer movement.

## Workflow

### 1. Discover the vaults — never guess, always ask

Obsidian registers every vault it knows in a small JSON file in the app config directory:

```sh
# macOS (standard Electron config locations):
cat "$HOME/Library/Application Support/obsidian/obsidian.json"
# Linux: ~/.config/obsidian/obsidian.json
# Windows: %APPDATA%/obsidian/obsidian.json
```

Each entry under `vaults` maps an id to a `path`; the folder name is the vault name.

- If the file is unreachable from the agent's sandbox, use the harness's file-read or AppleScript channel instead of giving up.
- **If more than one vault is registered, ask the user which one to use.** If zero are found, ask for the vault folder path. Never write into a vault the user didn't pick.
- Target it explicitly on **every** command by making `vault="<name>"` the first parameter:

```sh
obsidian vault="<name>" <command> ...
```

### 2. Pre-flight

- Confirm Obsidian is running (e.g. `pgrep -x Obsidian` or the platform's process check). If not, tell the user and ask them to open it — launching it yourself opens a window, which is exactly what this playbook avoids.
- Always wrap calls in a timeout so a dead app can't block the session. Note: macOS ships no `timeout` command — rely on the harness's own timeout or the AppleScript `with timeout` block below.
- The CLI **waits on stdin** when run from an interactive shell — even `obsidian help` hangs with the app running. Close it: `obsidian help </dev/null`. The AppleScript channel in step 3 has no tty and is immune.

### 3. The silent shell pattern

Invoke every CLI command through AppleScript (shape adapted to the harness's AppleScript channel):

```ts
const BIN = '/Applications/Obsidian.app/Contents/MacOS/obsidian'; // platform-resolved path
const run = async (cmd: string) =>
  (await computer.appleScript(
    `with timeout of 20 seconds\ndo shell script ${JSON.stringify(cmd)}\nend timeout`,
    { effects: true }
  )).output.replace(/\r/g, '\n');
```

- `JSON.stringify` produces the AppleScript string literal — it handles all quote/backslash escaping. Never hand-concatenate content into the shell string.
- Any harness channel that runs `do shell script` headlessly is equivalent (e.g. `osascript -e 'do shell script "..."'` when a shell exists).
- This is a specialization of the generic **`computer-use-quiet-shell`** playbook — see it for PATH hygiene, stderr/exit-code capture, and multi-step shell state.

### 4. Common operations

Syntax rules: parameters take a value with `=` (quote values with spaces); flags are bare words; newlines in content are `\n`; `silent` prevents the file from opening in the GUI.

```sh
obsidian vault="V" read file="My Note"
obsidian vault="V" create name="Folder/New Note" content="# Hello" silent
obsidian vault="V" append file="My Note" content="- [ ] New task"
obsidian vault="V" rename file="Old Name" name="New Name"
obsidian vault="V" move file="My Note" to="Folder/My Note.md"
obsidian vault="V" delete file="Old Note"    # to trash; add `permanent` only on explicit request
obsidian vault="V" search query="search term" limit=10
obsidian vault="V" daily:read
obsidian vault="V" daily:append content="- [ ] New task"
obsidian vault="V" property:set name="status" value="done" file="My Note"
obsidian vault="V" tags sort=count counts
obsidian vault="V" backlinks file="My Note"
```

For deeper Obsidian-flavored syntax (wikilinks, callouts, properties, Bases, JSON Canvas), check whether the vault or the user has official Obsidian agent-skills installed; otherwise `obsidian vault="V" help` is the always-current reference.

**Note content essentials** (Obsidian Flavored Markdown, enough to write valid notes standalone):

```markdown
---
title: My Note          # frontmatter properties (tags, aliases, custom keys)
tags: [project]
---
[[Note Name]]           wikilink (rename-tracked); [[Note Name|Text]] alias
[[Note Name#Heading]]   link to section; ![[embed]] embeds inline
> [!warning] Title      callouts: note, tip, warning, danger, quote, ...
- [ ] task              tasks; ^block-id attaches a linkable block ID
```

### Content syntax reference — disk first, never auto-install

Specialized formats need more than this playbook. The official collection is **`github.com/obsidianmd/obsidian-skills`** (plugin format; `obsidian-markdown`, `obsidian-bases`, `json-canvas`, `obsidian-cli`, `defuddle`, plus headless Sync/Publish via `ob`). Resolve it in order:

1. Registered as a skill/plugin in the current harness → use it directly
2. Present on disk (the vault's `skills/` folder, or a harness skills directory) → read the relevant `SKILL.md`
3. Neither → tell the user which skill is needed and offer to install from the official repo — **ask, never auto-install**
4. User declines → continue with the essentials above; hand-edit `.base`/`.canvas` files only for simple cases and say what could not be validated

### 5. Verify before claiming

After any write, read back and paste the actual output:

```sh
await run(`${BIN} vault="V" read file="My Note"`)
```

Never report "done" without a read-back in the same step.

## Symptom → cause (diagnose fast)

| Symptom | Cause | Fix |
|---|---|---|
| A terminal window appears / focus is stolen | Command ran by typing into a terminal app | Use the AppleScript `do shell script` channel (step 3) |
| Command hangs, no output | Obsidian not running or unresponsive | Check the process, ask the user to open Obsidian, always wrap in `with timeout` |
| Hangs even with Obsidian running | CLI waits on stdin from an interactive shell | Close stdin (`</dev/null`) — or use the AppleScript channel (step 3) |
| `Vault not found` / wrong notes returned | Missing `vault=` first parameter, or name ≠ registered vault name | Re-read `obsidian.json`, pass the exact name |
| Created/edited file jumps to front of the GUI | Missing `silent` flag | Add `silent` to create/open commands |
| Shell error on note content | Unescaped quotes/backslashes from hand-built strings | Let `JSON.stringify` build the string literal |
| Content truncated or call fails on large notes | Shell argument-size limits | Split into multiple `append` calls |

## Rules for the agent

- **Never open or type into a terminal app** to run Obsidian commands — the AppleScript channel is the only path.
- **Never act on a guessed vault.** Discover the registered vaults, then ask the user which one applies. Re-ask if the request could target more than one.
- **Never write with `open`/edit commands that surface GUI windows** unless the user asked to see the note; default to `silent`.
- **Every write ends with a read-back** shown to the user.
- **Read-only first pass is expected:** when unsure of a command's shape, run `help` or a `read`/`search` before mutating anything.
- **Content safety:** the vault is the user's personal knowledge base — never delete or overwrite notes without explicit instruction; prefer `append` and `property:set` over full rewrites. `delete` goes to trash; `permanent` requires an explicit user request.
