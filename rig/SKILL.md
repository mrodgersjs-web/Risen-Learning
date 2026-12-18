---
name: risen-blackboard-rig
description: "A shared blackboard for AI agents - one agent starts, another takes over, knowledge is shared and you stay in control - with signed receipts, a review role that sees results without access to the writer's log, and a team-level board where work, approved Skills and disagreements are visible. Use when asked to 'hand off to another agent', 'have a second agent review my results without seeing my log', 'track team decisions and disagreements', or 'create and govern team Skills'. RIG layer over dieidos/Risen-Learning; needs the dieidos MCP connector."
---

# Risen Learning (RIG layer over dieidos/Risen-Learning)

**A shared Blackboard for AI agents. One agent starts. Another takes over. You stay in
control.**

The distinctive capability is not the shared state. It is the **review role that verifies
a receipt without access to the writer's log**. Agent A produces a result and signs it.
Agent B checks the receipt and the results without being able to read A's private
record. That is a separation of duties that most multi-agent setups do not have.

Upstream's SDK, engine and plugin are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/Risen-Learning` (fork of `dieidos/Risen-Learning`, Apache-2.0)
- Upstream pinned: `018d37f`
- Upstream skills: `plugin/skills/dieidos-team-blackboard/SKILL.md`,
  `plugin/skills/dieidos-skill-creator/SKILL.md`
- Upstream docs: `docs/DEVELOPERS.md` (review code), `docs/DATA-SCIENTISTS.md` (check
  results), `docs/ENGINE.md` (responses, data sent, errors)

## The two skills

**`dieidos-team-blackboard`** — the shared memory and coordination layer through the
dieidos MCP connector. It reads what colleagues already know or decided, posts updates,
records decisions, flags disagreements, hands off tasks, asks teammates for input, and
governes the team's approved Skills.

Its own description gives the trigger set: colleagues, a team, a meeting, a decision, a
disagreement, a handoff, a request to someone, or an approved Skill to run, follow,
rephrase, delegate, take back, archive, settle or put to multi-agent review.

**`dieidos-skill-creator`** — creates new Agent Skills and corrects them while they are
being written. It interviews one question at a time, writes each confirmed answer through
the connector, drafts three test cases for the user to validate, has a manager approve,
and presents **only the `SKILL.md` the connector returns, unchanged**.

**Creating a Skill is another Skill.** When someone wants a new Skill, Claude follows
`dieidos-skill-creator` — it never writes a `SKILL.md` itself. And changing a cell of a
Skill (a step, a source, a tool, a human validation) is an **iteration**, not a
rephrasing, so it goes back to the creator, which reopens the canvas for the next
version. The previous version stays in history.

## The discipline the team skill enforces

Upstream's own description states it, and it is worth repeating because it is the part
most implementations skip:

- **Reads first, grounds the answer in what it read.**
- **Proposes before writing.** Never invents facts.
- **Writes nothing until the user says yes in the native question.**
- **Rephrases, delegates, takes back, settles or opens a review only when a manager
  asks.**
- **In an organisation of one**, the person is their own management: every gesture "a
  manager" makes, the person makes, under their own name.

And the language rule: the gestures' JSON and the words dieidos or the board returns are
repeated **exactly as returned**, in any language. Until the person has named their
organisation, it says "the organisation"; once they have, it uses their word for it.

## When to reach for it

- Work genuinely changes hands between agents, and the reviewer must not see the
  writer's reasoning. The receipt model is built for that.
- You need a **team-level** view: what was said, decided, requested and handed over.
- You need **disagreements** surfaced rather than resolved silently.
- You need Skills created and governed by the team, with versions in history.

## When not to

- You need a plain file-based blackboard with no MCP connector. Use
  `/shared-workspace-rig` (pure Markdown) or `/network-ai-rig` (signed grants and
  budgets).
- You need a local-only, no-daemon design and the connector is not available.
- You need a staged pipeline with review gates. Use `/icm-spec-rig`.
- You are building a Skill yourself, outside a team. Use the built-in `skill-creator`.

## RIG gates (binding)

- **Gate-D.** The blackboard holds team decisions and disagreements. Anything that leaves
  the organisation — publishing a decision, sending a message to a teammate's channel,
  any external call — stays `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false` until
  Mike approves the exact text. Source:
  `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets and no client facts in the blackboard.** A team board is shared with
  everyone concerned. Keychain names only; never print or store raw keys; never copy a
  client's facts into a team-visible cell. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  receipt, taken through a different path than the one that wrote it. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **The receipt is the proof, and the reviewer's independence is the point.** If the
  reviewer can read the writer's log, the separation of duties collapses and the
  receipt means much less.
- **"Proposes before writing" is not optional.** The team skill must not write to the
  board before the user says yes. A blackboard that accepts unreviewed writes is a log,
  not a coordination layer.
- **Do not write a `SKILL.md` by hand in this lane.** Upstream routes every
  Skill-creation and Skill-change request through `dieidos-skill-creator`, which owns
  versioning and history. Editing a `SKILL.md` directly breaks that chain.
- **A "rephrasing" and an "iteration" are different.** Changing a cell is an iteration
  and needs the creator plus a manager approval; a version bump is not a rephrase.
- **An organisation of one is still governed.** The person is their own management. The
  approval step does not disappear.
- **The MCP connector is required.** Without it these skills have no transport. Check
  the connector before assuming the skills are broken.
- **Do not confuse it with the other blackboard tools.** This one is an MCP connector
  with signed receipts and a team organisation model. `network-ai` is local scripts with
  advisory tokens. `agent-shared-workspace` is pure Markdown.

## Files

| Path | What it is |
|------|------------|
| `plugin/skills/dieidos-team-blackboard/SKILL.md` | The team coordination skill |
| `plugin/skills/dieidos-skill-creator/SKILL.md` | The Skill creation and iteration skill |
| `docs/DEVELOPERS.md` | How to review code with the Blackboard |
| `docs/DATA-SCIENTISTS.md` | How to check results and share signed receipts |
| `docs/ENGINE.md` | The engine reference: responses, data sent, errors |
| `rig/SKILL.md` | This layer |

## Terms

- **Blackboard** — the shared record: what was said, decided, requested and handed over.
- **Shared board** — the live view of the organisation's work, approved Skills and
  disagreements.
- **Receipt** — a signed result artifact the reviewer can verify without the writer's log.
- **Manager** — the role that approves Skills and settles disagreements. In an
  organisation of one, that is the person.
- **Gesture** — a discrete action the team skill can take, carried as JSON.
- **Cell** — one editable part of a Skill: a step, a source, a tool, a human validation.
- **Iteration** — a change to a cell, which reopens the Skill's canvas for a new version.
- **Rephrasing** — a change of conduct that keeps the Skill's cells intact.

## Limits

- The skills need the **dieidos MCP connector**. Without it they have no transport.
- The receipt model is upstream's. This layer has not independently verified the
  signature scheme.
- The team model is opinionated: it routes Skill creation through a second skill and
  requires manager approval. That is upstream's design, not a default you can opt out of
  inside the skill.
- It is a team-level tool. It is heavier than a plain shared-state file for small
  projects.
- Apache-2.0, not MIT. Note the difference from the other blackboard repos here.
- This layer documents and installs the skills. It does not host them; the fork is the
  source of truth for file contents.

## Sources

- `README.md` — the "One agent starts. Another takes over. You stay in control" framing,
  the four worked examples (Shop, Accounts, Iris, HAR) showing that agent B checks the
  receipt "without access to A's log", and the developer vs data-scientist guide split
- `plugin/skills/dieidos-team-blackboard/SKILL.md` — the shared memory and shared board
  distinction, "Creating a Skill is another Skill", the iteration-vs-rephrasing rule, the
  manager-approval chain, the "proposes before writing" and "writes nothing until the
  user says yes" discipline, the seven rules, and the language rule about repeating
  returned text exactly
- `plugin/skills/dieidos-skill-creator/SKILL.md` — the interview-one-question-at-a-time
  flow, the three test cases, manager approval, "presents only the SKILL.md the connector
  returns, unchanged", and the version-history rule; version 12, ~45 human-minutes
- `docs/ENGINE.md` — the engine reference
- `LICENSE` — Apache-2.0
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/Risen-Learning> at `018d37f`;
  upstream <https://github.com/dieidos/Risen-Learning> at `018d37f`; both Apache-2.0
