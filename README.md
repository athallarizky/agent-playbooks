# Agent Playbooks

> A personal collection of reusable AI agent workflows. Each playbook is a SKILL.md document — a briefing for AI agents that encodes a repeatable task pattern.

## What's Inside

```
agent-playbooks/
  ai-guided-learning/SKILL.md          ← Research-first, phased learning workflow
  feature-workflow/SKILL.md            ← Universal, stack-agnostic feature development lifecycle
  security-audit/SKILL.md              ← Secrets, PII, and security checks before commit/publish
  git-workflow/SKILL.md                ← Conventional commits, pre-push audit, no auto-commit
  linkedin-writing/SKILL.md            ← LinkedIn post writing in Athalla's voice + style
  sprint-driven-development/SKILL.md   ← Structured sprint workflow for AI-agent-driven projects
  repo-triage/SKILL.md                 ← Fast malware/supply-chain scan for newly cloned repos
  concept-lab/SKILL.md                 ← Learn engineering concepts via small hands-on experiments
  codebase-tour/SKILL.md               ← Guided, evidence-first feature-by-feature tour of any repo (built for lightweight models)
  handbook-workflow/SKILL.md           ← Centralized docs management, symlink sync, zero-leakage
  pasted-content-cleanup/SKILL.md      ← Clean up, format, and de-noise pasted web clipper markdown
  cross-lang-analogy/SKILL.md          ← Explain new programming languages via analogies from familiar ones
  gh-incident-response/SKILL.md        ← GitHub compromise response: detect → contain → recover → verify
  gh-incident-response/scripts/        ← Reusable scripts (event capture, IOC scan, ref restore, marker cleanup)
  orca-provider-switcher/SKILL.md      ← Switch Orca's spawned Claude across profiles without breaking launches/chats
  obsidian-valet/SKILL.md              ← Operate Obsidian vaults headlessly via the CLI + AppleScript do shell script (no focus stealing)
  computer-use-quiet-shell/SKILL.md    ← Generic transport: run shell commands from computer-use agents with no window and no focus steal
```

## How It Works

Every directory here contains a `SKILL.md` — a workflow recipe that any AI agent (Claude Code, Cursor, Copilot) can follow. Just activate the playbook and the agent knows exactly what to do.

## Why SKILL.md?

SKILL.md files act as **briefing documents** for agents. The agent reads the SKILL.md first, then applies the workflow to whatever context you provide. No need to re-explain patterns every session.

## Available Playbooks

| Playbook | What It Does |
|----------|-------------|
| `ai-guided-learning` | Learn a new tech by building a real project — research → architecture → phased build |
| `feature-workflow` | Universal 7-phase feature development lifecycle for onboarding and building features in any codebase |
| `security-audit` | Scan repos for secrets, PII, and security issues before committing or open-sourcing |
| `git-workflow` | Enforce conventional commits, pre-push audit checklist, and no auto-commit/push |
| `linkedin-writing` | Write LinkedIn posts in Athalla's conversational Indo-English tech storytelling style |
| `sprint-driven-development` | Structured sprint workflow: discovery → planning → phased execution → retro, with full traceability and LLM delegation support |
| `repo-triage` | Fast static scan of a newly cloned repo for malware, obfuscation, malicious scripts, network exfiltration, and supply-chain risks |
| `concept-lab` | Turn engineering concepts into small learning projects — understand → analogy → build → experiment → compare alternatives → break it → reflect |
| `codebase-tour` | Guided learning tour of any repo — silent survey → e2e feature map with options → one deep-dive per message (live evidence, path:line refs, hands-on, checkpoint grading). Written for lightweight models: prescriptive templates, anti-hallucination rules |
| `handbook-workflow` | Centralized documentation management — co-locate sprint docs/findings in projects, zero-leakage symlink, and version control in engineering-handbook |
| `pasted-content-cleanup` | Clean up, format, and remove noise from content clipped/pasted from web extensions (e.g. webpage-to-md) without losing core content |
| `cross-lang-analogy` | Explain new programming language syntax and paradigms via 1-to-1 analogies from familiar languages |
| `gh-incident-response` | Full response playbook for GitHub account/repo compromise — evidence capture, attribution, containment gates, ref restore, marker cleanup, and verification (with reusable scripts) |
| `orca-provider-switcher` | Switch the Claude profile Orca spawns (e.g. zai-claude → 9router-claude) — real-PATH wrapper, live settings override, transcript migration, symptom→cause diagnostics |
| `obsidian-valet` | Read/write Obsidian vaults from any agent session without opening windows — AppleScript `do shell script` transport, vault discovery (ask, never guess), timeout-wrapped calls, read-back verification |
| `computer-use-quiet-shell` | The generic transport behind `obsidian-valet`: let a computer-use agent run any CLI headlessly via AppleScript `do shell script` — absolute-path hygiene, stdin/timeout guards, symptom→cause diagnostics |

More coming soon.

