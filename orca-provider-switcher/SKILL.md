# Orca Provider Switcher

> Switch the Claude agent that Orca spawns from one profile to another (e.g. `zai-claude` → `9router-claude`) without breaking launches or orphaning old chats.

## Trigger

The user will say things like:
- "Switch my Orca agent to X"
- "Change the provider in Orca to `<profile>`"
- "Move Orca from zai-claude to 9router-claude"
- "My agent hits glm, I want it on 9router"
- "Orca says 'isn't a program Orca can find' / `agentCommandFailed` / 'No conversation found with session ID'"

## The core fact

Orca spawns the agent **directly** (`execvp`, PATH lookup) — it does **not** source your shell rc. So:
- Shell **functions** in `.zshrc` (like `zai-claude()`, `9router-claude()`) are **invisible** to Orca. The override must be a real **executable on PATH**.
- The override can be launched with a **minimal PATH** (`/usr/bin:/bin:/usr/sbin:/sbin`), so the wrapper must not rely on `claude` being found by bare name.
- The authoritative settings store is Orca's **sqlite** `profile-state.db` (domain `settings`), **not** `orca-data.json` (a stale export). Reading the JSON gives wrong answers.

## Workflow

### 1. Confirm the target profile and live state

Locate the profiles (each is a `CLAUDE_CONFIG_DIR`):
```sh
ls -d ~/.claude ~/.zai-claude ~/.9router-claude ~/.moat-claude 2>/dev/null
```

Read the **live** override (sqlite, not JSON):
```sh
DIR="$HOME/Library/Application Support/Orca/profiles/local-default"
sqlite3 "$DIR/profile-state.db" \
  "SELECT payload FROM profile_state_documents WHERE domain='settings';" \
  | python3 -c "import json,sys;print(json.load(sys.stdin).get('agentCmdOverrides'))"
```

Also confirm which dir the running agent actually uses (ground truth):
```sh
for pid in $(pgrep -x claude); do
  echo "PID $pid: $(ps eww $pid | tr ' ' '\n' | grep -E '^CLAUDE_CONFIG_DIR=')"
done
```

### 2. Create a real PATH wrapper for the target profile

Write `~/.local/bin/<profile-name>` (that dir is already on Orca's PATH and on its resolver's fallback list), then `chmod +x`:
```sh
#!/bin/sh
# Orca-spawnable wrapper: runs claude with the <profile> profile.
# Orca execs overrides directly (no rc source), so this must be a real PATH
# executable; it launches claude by absolute path so a minimal spawn PATH
# can't hide it and an interactive-shell function can't shadow it.
self="$HOME/.local/bin"
claude="$self/claude"
[ -x "$claude" ] || claude="$(command -v claude)" || { echo "<profile>: claude not found" >&2; exit 127; }
CLAUDE_CONFIG_DIR="$HOME/.<profile>" PATH="$self:$PATH" exec "$claude" "$@"
```

**Why absolute `claude`:** Orca's worst-case PATH omits `~/.local/bin`; a bare `exec claude` then fails with `agentCommandFailed`. Resolve `claude` to an absolute path up front.

**Discover `claude`'s real location first** so the fallback works:
```sh
command -v claude; ls -la ~/.local/bin/claude 2>/dev/null
```

### 3. Verify the wrapper the way Orca will run it

```sh
# Resolves like Orca (minimal PATH, path lookup):
env -i PATH="/usr/bin:/bin:/usr/sbin:/sbin" sh -c 'command -v <profile>'
# Spawns like Orca (minimal env):
env -i HOME="$HOME" PATH="/usr/bin:/bin:/usr/sbin:/sbin" ~/.local/bin/<profile> -p "reply exactly: OK"
```
Both must succeed before touching Orca settings. If the spawn prints `Not logged in`, the config dir is wrong — check `CLAUDE_CONFIG_DIR`.

### 4. Set the override in Orca

**Preferred:** Settings → Agents → Claude → Command = `<profile>` (the wrapper name). Reset then re-set if Orca reports a stale "can't find".

**Guaranteed fallback:** put the **absolute path** in the same field — it skips PATH search entirely:
```
/Users/<you>/.local/bin/<profile>
```

**Only if editing files directly (Orca quit first):** modify the `settings` payload row in `profile-state.db`, not `orca-data.json`.

### 5. Migrate old chat transcripts (only if resuming matters)

Claude looks for a session's `.jsonl` under `$CLAUDE_CONFIG_DIR/projects/<encoded-cwd>/`. Switching profiles **orphans** every transcript recorded under the old profile — resuming them fails with `No conversation found with session ID: <id>`.

Find the orphans and copy them across (no overwrite, keep mtime, source untouched):
```sh
ENC='-Users-me-proj'   # launch folder with '/' → '-' (leading '/' → leading '-')
SRC="$HOME/.<old-profile>/projects/$ENC"
DST="$HOME/.<new-profile>/projects/$ENC"
mkdir -p "$DST"
for f in "$SRC"/*.jsonl; do b=$(basename "$f"); [ -f "$DST/$b" ] || cp -p "$f" "$DST/$b"; done
# verify
cmp -s "$SRC/<sid>.jsonl" "$DST/<sid>.jsonl" && echo IDENTICAL
```

The encoded-cwd directory name is the launch folder with each `/` → `-` (and a leading `/` → leading `-`), e.g. `/Users/me/proj` → `-Users-me-proj`.

### 6. Restart and retry

Re-open the chat in Orca. If launch still fails, Orca cached the failed detection — reset the Command field and set it again.

## Symptom → cause (diagnose fast)

| Symptom | Cause | Fix |
|---|---|---|
| `'X' isn't a program Orca can find` (`agentCommandNotRunnable`) | Override is a shell function, or no executable on PATH | Make a real wrapper in `~/.local/bin` (step 2) |
| `agentCommandFailed` with `command not found` | Wrapper ran but `claude`/child not found (minimal PATH) | Call claude by **absolute path** in wrapper |
| `No conversation found with session ID: <id>` | Transcript lives under the old profile | Copy `.jsonl` across (step 5) |
| Wrong model/provider still answering | Read `orca-data.json` (stale) instead of `profile-state.db` | Re-read from sqlite / Settings UI |

## Model aliases (when switching providers, not just profiles)

A profile's model routing lives in `~/.<profile>/settings.json`:
```
ANTHROPIC_DEFAULT_HAIKU_MODEL / _SONNET_MODEL / _OPUS_MODEL
```
Verify a router alias/back-end actually answers before trusting it (9router example — `$TOK` from `settings.json`'s `ANTHROPIC_AUTH_TOKEN`):
```sh
curl -s -X POST http://127.0.0.1:20128/v1/messages \
  -H "x-api-key: $TOK" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" \
  -d '{"model":"<name>","max_tokens":8,"messages":[{"role":"user","content":"hi"}]}'
```
`No active credentials for provider: <x>` → that back-end is dead; repoint the alias at a working one.

## Rules for the agent

- **Read before write.** Confirm the live override from `profile-state.db` and the running process env before changing anything.
- **Never print a token or API key** you read from a `settings.json` or sqlite dump — reference it as `<token from settings.json>`. If you must dump a DB, warn the user that secrets may surface and recommend rotation.
- **Wrappers are additive and reversible.** Don't delete the old profile's wrapper or transcripts; copy, don't move.
- **Verify like Orca does** — minimal-PATH resolve + minimal-env spawn — before declaring success. A wrapper that works in your interactive shell proves nothing.
- **Migration is opt-in.** Only copy transcripts when the user wants to resume old chats; otherwise leave them and start fresh.
- **Never auto-edit Orca settings files while Orca is running** — prefer the Settings UI, or quit Orca first.