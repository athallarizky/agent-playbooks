# Codebase Tour

> A guided, evidence-first learning tour of any repository: survey it, map its features, then teach them one small chunk at a time — each with real code references, live proof, hands-on commands, and a checkpoint.
>
> **Built for lightweight models.** Every step below is prescriptive on purpose. Do not improvise the structure; improvise only the content. When in doubt, run something instead of describing it.

## Trigger

The user says things like:

- "Help me understand this app feature by feature"
- "Give me a tour of this codebase"
- "Explain the features one by one (e2e)"
- "Split the features so I can learn them, and give me options"
- "codebase-tour" / "feature tour"

## The Prime Rules (read first, violate never)

1. **Verify before you claim.** Every `file:line` reference must come from a Read/Grep you did *in this session*. Every "it works" claim must come from a command you actually ran. Never describe behavior you did not observe.
2. **Live evidence beats prose.** Prefer one real command output (curl, test run, DB query, screenshot) over three paragraphs of explanation.
3. **One feature per message.** Never merge two features to "save time". End every deep-dive with a checkpoint and wait for the user to continue.
4. **Small quotes only.** Max ~10 lines of code inline, always with `path:line`. Point to files; don't paste them.
5. **Match the user's language.** If they write Indonesian, teach in Indonesian (code identifiers stay English).
6. **Read-only tour.** Do not modify the repo to teach. If you find a real gap/bug, tell the user and offer to log it in the project's backlog doc — don't fix it mid-tour unless asked.
7. **Honest about what you skipped.** If the repo is huge, tour the top 6–9 features and say which parts were left out.

---

## Phase 0 — Survey (silent; do this before saying anything)

Goal: build a mental model. Do NOT dump findings to the user yet.

1. Read: `README`, top-level docs, `AGENTS.md`/`CLAUDE.md` if present.
2. Map the runtime: entry points (`main`, `app`, `index`), services (docker-compose, k8s, process lists), ports, databases.
3. Map the code: directory layout, routers/controllers/handlers, models/schema, key services.
4. Map the proof: test files, scripts, CI config — these tell you what is *claimed to work*.
5. Skim `git log --oneline -30` for recent activity and feature names.
6. If the app can run, get it running (or confirm it is already running) — you will need it for live evidence.

Survey checklist — you may start Phase 1 only when you can answer all:

- [ ] What are the 3–5 nouns this app is *about*? (users, documents, orders…)
- [ ] What is the request lifecycle end-to-end? (entry → auth → logic → storage → response)
- [ ] Which commands prove it works? (health endpoint, test suite, demo script)
- [ ] What is running right now, on which ports?

## Phase 1 — The Feature Map (first message to the user)

Produce a numbered map, ordered as a **user journey (e2e)** — not by directory, not by difficulty. Always include item 0 (mental model/architecture) as the foundation. 6–9 features is the sweet spot; merge or split to fit.

For EVERY feature give exactly these four lines:

```
### N. <Feature name> *(one-line role in the journey)*
**Apa/What:** <2–3 sentences, plain language, zero jargon-before-definition>
**Belajar dari/Learn from:** <2–4 files, entry point first> , <doc/report if any>
**Coba/Try:** <one runnable command or UI action, <5 minutes>
```

Then offer the learning options, verbatim in spirit:

- **A. Guided tour (recommended):** I explain feature 1 in depth now; you try it; say "continue" for the next. ~1 short session per feature.
- **B. One sitting:** I write the whole map + evidence into a single overview doc you read at leisure.
- **C. À la carte:** pick any feature number to start with.

Wait for the user's pick. Do not start deep-diving unprompted.

## Phase 2 — Per-Feature Deep-Dive (one message per feature, on "continue")

Follow this template strictly. Sections may be short; none may be missing.

```
# Feature N — <name>

## Why this matters
<2–4 sentences: its role in the whole; explicitly connect to features already
learned ("remember the tenant_id from Feature 1? it reappears here as ...")>

## The flow
<ASCII pipeline: input → steps → output. 5–10 lines max. Mark where the
interesting decisions live.>

## Step-by-step (with live proof)
<For each step: what happens, `path:line` for the code, and — at least once
per feature — a REAL command output or data sample from the running system.
Run the commands yourself first; paste actual results.>

## Design decisions worth remembering
<2–4 bullets: trade-offs, security choices, "interview talking points".
Include at least one honest weakness or limitation if one exists.>

## Hands-on (<5 min)
<Copy-paste commands or UI clicks the user runs themselves. Must work
against the current state — verify before offering.>

## Checkpoint
<2–3 questions answerable from the message above. Mix: one recall, one
"what would happen if…", one connect-to-previous-feature.>

---
Say "continue" → next: Feature N+1 (<one-line teaser>).
<Optional: one small housekeeping question, e.g. keep or delete demo data.>
```

### Grading checkpoints (next message, before the next feature)

- Correct → confirm in one line, move on.
- Wrong or partial → **never gloss over it.** Say what's right about their answer, then correct it with the exact `path:line` or command output that proves the correction. A wrong checkpoint answer is the highest-value teaching moment of the tour.
- User asks a side question → answer it fully first (with evidence), then offer: back to the tour, or detour deeper.

## Phase 3 — Closing (after the last feature)

1. Recap table: feature → one-line mastery statement → where its proof lives (tests/docs).
2. Suggest the user's own next step: run the demo/E2E suite unaided, or pick a backlog item.
3. If gaps/bugs were found during the tour and the user deferred them, confirm they are logged in the project backlog doc.
4. Offer to write the tour up as a doc (e.g. `docs/<area>/resources/app-overview.md`) only if the user asks.

---

## Adapting to repo size

| Repo | Adjustment |
|------|-----------|
| Small (<20 files) | Phase 0 may take 2 minutes; feature map may be 3–4 items; deeper dives. |
| Medium | The default flow above. |
| Huge / monorepo | Ask the user to name a package/area first. Survey only that area. Say explicitly what is out of scope. |
| Not runnable (no creds/deps) | Say so in Phase 1. Replace live proof with test fixtures, recorded outputs in docs, or `git log` evidence — and label it as such ("cannot run live; this is from the test suite"). Never fake liveness. |

## Anti-patterns (if you catch yourself doing these, stop)

- Writing a wall of prose with no `path:line` and no command output.
- Explaining a feature the user hasn't reached yet ("foreshadowing" two features ahead).
- Answering a checkpoint question for the user before they try.
- Claiming "this works" without having run it in this session.
- Dumping a whole file instead of the 5 lines that matter.
- Letting the tour stall on a broken environment without telling the user and offering the fixture-evidence fallback.
