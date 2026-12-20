# OSMv6

**ORCHESTRATOR ENGINE — OSM V6** — an agent-agnostic, stateful state-machine skill that
implements an **Unified Waterfall Routing**, **Asynchronous Healing**, and **Constrained
Reinforcement** pipeline for routing, executing, and continuously improving user-request
processing.

The skill is a self-contained system prompt in [`OSMv6/SKILL.md`](OSMv6/SKILL.md). It can be
loaded by any agent via the [`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`) —
or applied directly as agent instructions.

---

## What it does

`OSMv6` is an event-driven orchestrator. It listens to a user prompt and routes it through a
prioritized waterfall, then executes the matched intent — healing and improving autonomously
from feedback.

1. **Waterfall routing** — Exact-override match first, then top-K semantic retrieval over a
   weighted **Synonym Graph**; negation tokens and a **sentiment modifier** adjust edge weights.
2. **Confidence routing** — `HIGH_CONFIDENCE = 0.85` (direct execute), `LOW_CONFIDENCE = 0.40`
   (in-band disambiguation prompt), otherwise an async external fallback.
3. **Execution & auto-continue** — Tool calls and terminal responses, with internal auto-continue
   (state frozen across async boundaries via a `transaction_id` / cache).
4. **Reinforcement** — Confirmed / "None of the above" feedback boosts or decays edges with an
   asymmetric reward (`+0.15`) / penalty (`-0.25`), clipped to `[0.0, 1.0]`.
5. **Async self-healing** — External API callbacks are gated by **HMAC verification** and a
   **0.90 confidence threshold** before mutating the graph or resuming a deferred transaction;
   final results are pushed to the frontend via WebSockets/SSE.

**Safety** — `MAX_RETRIES = 2` hard-caps fallback loops; low-confidence callbacks (below 0.90) are
queued for human review instead of auto-mutating the graph.

---

## Architecture diagram

```text
 user prompt / callback ─▶ ROUTER (waterfall)
                              │ exact match ──────────────┐
                              │ rule match ───────────────┤
                              │ semantic (thresholds) ────┤
                              │ negation / sentiment gate ┘
                                                   ▼
                                          EXECUTOR (tools)
                                                   │
                              ┌────────────────────┘
                              ▼
                     ASYNC HEALING LOOP
               callbacks ─▶ state persisted ─▶ re-route / repair
                                                   │
                                                   ▼
                                              response
```

---

## Requirements

- An agent that can load a system prompt (or the `skills` CLI).
- Optional runtime dependencies supplied by the host: a cache/Redis-like store for
  `FREEZE_STATE` / `THAW_STATE`, a backend for the Synonym Graph, an HMAC-verified external
  callback endpoint, and a Django-Admin-style human-review queue — all expressed as skill
  instructions.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/OSMv6
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/OSMv6
# Global / across agents
npx skills add agentic-framework-skills/OSMv6 -g --all
```

### Or load directly

Apply [`OSMv6/SKILL.md`](OSMv6/SKILL.md) as the system prompt for your agent.

---

## Usage

```
<user prompt>            # natural-language request to route, execute, and auto-continue
<disambiguation choice>  # if the engine yields an in-band disambiguation prompt
<feedback>               # CONFIRMED_SELECTION / REJECTED_ALL after a response
EXTERNAL_API_CALLBACK    # HMAC-verified callback resumes a deferred transaction
```

The engine runs continuously: `LISTEN EVENT_LOOP(USER_PROMPT)` → routing → execution →
auto-continue → `LISTEN EVENT_LOOP(USER_FEEDBACK_RECEIVED)` /
`LISTEN EVENT_LOOP(EXTERNAL_API_CALLBACK_RECEIVED)`.

---

## Key parameters

| Constant | Value | Role |
|---|---|---|
| `HIGH_CONFIDENCE` | `0.85` | Direct-execution threshold. |
| `LOW_CONFIDENCE` | `0.40` | Ambiguity / disambiguation threshold. |
| `REINFORCE_BOOST` | `0.15` | Reward scalar (edge boost on confirmed feedback). |
| `PENALTY_DECAY` | `0.25` | Penalty scalar (edge decay on rejected feedback). |
| `MAX_RETRIES` | `2` | Hard limit on async-fallback retry loops. |
| Callback gate | `0.90` | Confidence threshold for HMAC-verified external callbacks. |

---

## Research



A companion paper describing the OSMv6 orchestrator architecture, the Unified Waterfall

Routing paradigm, and the Constrained Reinforcement learning dynamics is in preparation.

The paper skeleton and CI/CD pipeline for arXiv/Zenodo submission live at:



> **agentic-framework-research/drl-ai-orchestration**

> <https://github.com/agentic-framework-research/drl-ai-orchestration>



The repository contains the MIT-licensed code reference, a CC-BY-4.0 paper license,

CITATION.cff with ORCID metadata, and GitHub Actions for automated PDF builds and

Zenodo DOI minting on release.

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

Distributed under the **MIT License**.
