# Computer Use Quiet Shell

> Run shell commands from a **computer-use agent** without ever opening a window: AppleScript `do shell script` returns stdout as a string — no Terminal.app, no focus stolen, no pointer moved. The generic transport behind playbooks like `obsidian-valet`.

## Trigger

The user will say things like:
- "My computer-use agent keeps opening Terminal and stealing focus"
- "Run this CLI command in the background from the agent"
- "The agent only has GUI tools but needs command output"
- "Quiet shell" / "computer use shell without a window"

## The core facts

1. **Typing into a terminal app via `computer.type` works but is hostile**: the window comes forward, and correctness depends on prompt detection, autocomplete popups, and ANSI rendering. Avoid it for anything multi-step.
2. **AppleScript `do shell script` is a headless shell channel.** It runs the command, returns stdout as a plain string, and touches no window. Any harness that can evaluate AppleScript (`computer.appleScript`, an `osascript` bridge, an MCP AppleScript tool) can use it.
3. **The shell is minimal.** `do shell script` runs `/bin/sh` with a small PATH (`/usr/bin:/bin:/usr/sbin:/sbin`) and never sources rc files — no aliases, no shell functions, no nvm/brew/env customizations unless stated explicitly.
4. **macOS has no `timeout` binary.** Enforce deadlines with the AppleScript `with timeout` block or the harness's own call timeout.

## Workflow

### 1. Confirm the channel once

```ts
await run("echo ok");   // expect "ok"
```

If no AppleScript channel exists but the harness has a real shell tool, use the shell directly — this playbook is only for GUI-only agents. If neither exists, say so; do not fall back to typing into Terminal.

### 2. The call pattern

```ts
const run = async (cmd: string) =>
  (await computer.appleScript(
    `with timeout of 20 seconds\ndo shell script ${JSON.stringify(cmd)}\nend timeout`,
    { effects: true }
  )).output.replace(/\r/g, '\n');
```

- **`JSON.stringify` builds the string literal** — it escapes quotes/backslashes correctly. Never hand-concatenate dynamic content into the AppleScript or shell string.
- **stderr is dropped and a nonzero exit surfaces as an AppleScript error.** For reliable capture, end commands with `2>&1; echo exit=$?`.
- **Some CLIs block waiting on a tty.** Append `</dev/null` when a command hangs with the process otherwise alive.

### 3. Command hygiene

- Resolve binaries to **absolute paths** first (`command -v <tool>` in a probe, or the platform-standard install path). A tool that works in the user's Terminal may simply not exist on this PATH.
- **State does not persist between calls** — each `do shell script` is a fresh `/bin/sh`. Chain dependent steps with `&&` in one command, or use absolute paths everywhere.
- Truncate or filter long output inside the command (`| head`, `--limit`) rather than returning megabytes to the agent's context.

### 4. Verify like a skeptic

- Run the read-only probe (`--help`, `list`, `read`, `echo`) before any mutating command.
- After a write, read the result back through the same channel and paste the actual output. "It works" without a read-back from this session is a claim, not evidence.

## Symptom → cause (diagnose fast)

| Symptom | Cause | Fix |
|---|---|---|
| A Terminal window pops up / focus is stolen | Agent typed into a terminal app | Use `do shell script` (step 2) |
| `command not found` though it works in the user's Terminal | Minimal PATH, rc files never sourced | Absolute binary path |
| Command hangs forever | Waiting on stdin, or the target app isn't running | `</dev/null` + `with timeout`; check the app's process |
| AppleScript error with no useful text | Command exited nonzero (stderr is dropped) | End with `2>&1; echo exit=$?` |
| `cd`/env var "forgotten" between steps | Each call is a new shell | Chain steps with `&&`, or absolute paths |
| Huge context dump | Raw command output is unbounded | Filter inside the command (`head`, `--limit`, `-q`) |

## Worked example

The `obsidian-valet` playbook applies this transport to the Obsidian CLI: vault discovery, app-running preflight, per-vault targeting, and note read-back. When this playbook feels too generic, read that one.

## Rules for the agent

- **Never open or type into a terminal app** to run a command when the AppleScript channel is available — that is the whole point of this playbook.
- **Every call is timeout-wrapped**, every dynamic string is `JSON.stringify`-escaped, every write ends with a read-back.
- **Never embed secrets in the command string** — it can surface in logs and transcripts; reference where the credential lives instead.
- **Ask before installing anything** to satisfy a missing command; report the gap and let the user decide.
- **This is transport only**: it grants no special permissions and changes nothing on the user's system. A read-only verification pass before writes is expected, not optional.
