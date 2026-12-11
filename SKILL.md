---
name: magi-council
description: The MAGI council — MELCHIOR-1, BALTHASAR-2 and CASPER-3 — three frontier models draft competing runbooks for a novel project shape; synthesize by fault line. Owner approval required.
---

# MAGI Council

Three independent seats, three model families, one plan. Use when a project is **novel in shape** and
expensive enough that a bad plan is worse than three expensive drafts. The council writes a plan; it never
executes. Execution stays with the crew on default models.

## The MAGI frame

The name is a working discipline, not decoration.

- **Three seats, three families.** One model cannot audit itself; three samples from the same family are
  one sample at triple price.
- **The names are labels, not personalities.** MELCHIOR-1, BALTHASAR-2 and CASPER-3 are fixed designations
  so results are comparable across runs. No seat has a vote, seniority, or a specialism implied by its
  name. Do not assign one seat the "creative" role and another the "cautious" role — that collapses the
  independence the council exists to buy.
- **Agreement is the weakest evidence in the room.** See the synthesis rules below.

Canonical spelling is **MELCHIOR** (not Mechior). The numerals are seat numbers, not iterations.

## Preconditions — all three, or do not convene

1. **Owner approval for this specific project.** Council spend is discretionary, so the person paying says
   yes per project, not per month. Record who approved and when in `council/<slug>/00-brief.md`.
2. **Novelty check.** If an existing template, prior runbook, or `publish-skills/_QUEUE.md` shape already
   covers it, adapt that instead. Convening three frontier models to re-derive a known shape buys nothing.
3. **A written brief.** One page: objective, what done looks like, deadline, budget ceiling, and what is
   explicitly out of scope. If the brief is vague, the three drafts will be three florid plans for a
   generic company.

## Roster

| seat | designation | model | why |
|---|---|---|---|
| 1 | **MELCHIOR-1** | `openrouter/~openai/gpt-astra-latest` | GPT-6.2 Astra |
| 2 | **BALTHASAR-2** | `openrouter/google/gemini-4-carbon` | Gemini 4 Carbon — frontier reasoning tier at $4/$20 (Neon was $3/$15 and sat below frontier) |
| 3 | **CASPER-3** | `openrouter/~anthropic/claude-opus-latest` | Claude 5.5 Opus |

Verify each resolves before spawning (`openclaw models list | grep <name>`). If one is unavailable,
substitute a comparable frontier model and **record the substitution and its reason** — never quietly run
two and call it a council.

Draft files: `02a-draft.md` = MELCHIOR-1 · `02b-draft.md` = BALTHASAR-2 · `02c-draft.md` = CASPER-3.

## Procedure

**1. Create the run directory.** Everything lives in `council/<slug>/` in the workspace: `00-brief.md`,
`01-pack.md`, `02a-draft.md`, `02b-draft.md`, `02c-draft.md`, `03-synthesis.md`, `04-runbook.md`,
`05-cost.md`. The directory is the record; a conversation is not.

**2. Build the context pack (`01-pack.md`).** This determines draft quality more than model choice does.
Include:

- crew roster with each member's lane and proven capability
- what we already own (tools, accounts, repos, skills) that the plan must reuse
- constraints: budget, time, approvals, anything legally fixed
- prior attempts and how they failed — the single most useful section
- **the owner's directive, verbatim, as an appendix.** The one-page brief stays the primary handoff; the appendix preserves the exact wording the brief was derived from, so a nuance lost in summarization is still visible to every seat.
- the business context: who the customer is and what success pays for

**3. Spawn the three seats — file-first, short output.** Identical task text, different model, isolated
context, no execution authority.

Rules, learned the expensive way on 2026-12-06 (four seat attempts, four failures — BALTHASAR-2 and
CASPER-3 spent their whole output budget reasoning and never called the deliverable tool, twice each):

- **Never ask a seat for a long runbook in one turn.** Ask for a disposition table, the decision rule in
  one sentence, and three risks — **≤800 words**, delivered in the final message or written to
  `council/<slug>/02<x>-draft.md` in at most three sections.
- **No `collect` + `outputSchema` for long prose.** Those models answer in prose, the run is scored
  `structured_output was not called`, and the content is lost even though it existed. Use ordinary children
  that write a file.
- **Concurrency follows config.** `agents.defaults.subagents.maxConcurrent` and `maxChildrenPerAgent` are global defaults, not per-agent settings; set both to at least the number of seats (3 for a full council), verify both with `openclaw config get`, then spawn all three. Lower caps queue or refuse the third seat; the run record must say so, and the missing concurrent seat is a recorded condition, not a silent downgrade.
- **Thinking follows the caller's default unless the owner says otherwise.** Council seats run at the caller's subagent thinking level (main: `high`). Raise it to `ultra` or `max` only when the owner's directive explicitly asks for a higher thinking tier for this run; record the level in `05-cost.md`. Do not raise it on the orchestrator's own judgment — cost predictability is the owner's call.
- **Make the first tool call a `write` of a complete rough draft** — all three sections, even if thin — then
  read the pack and revise it. A skeleton is not an artifact: a seat that writes only headers, reads the
  pack, and ends its turn leaves nothing to synthesize, which happened to BALTHASAR-2 on 2026-12-08 while
  both seats that wrote a full draft first landed files. Keep this as the first instruction in every seat
  brief, before any reading.
- **Put the output counts in the brief and verify them yourself before writing it.** A seat will fill a
  table with 17 rows if you say 17; the runbook that follows is only as complete as the enumeration it
  inherits.
- **After two failures, stop re-running.** Pull the seat's content from its transcript (`sessions_history`)
  and file it as findings with an explicit "no artifact" note. Its analysis is often sound; only the
  artifact is missing.

```
sessions_spawn({
  task: <brief + pack + "Write council/<slug>/02<x>-draft.md in three sections, <=800 words, then reply with five bullets.">,
  model: "openrouter/~openai/gpt-astra-latest",
  runTimeoutSeconds: 1800
})
```

Await completion events. A seat that errors or times out is recorded as failed with its error text;
synthesis proceeds only if **at least two** seats contributed content, and the record states which seats
contributed and which produced no artifact.

**4. Read all three end to end before writing a word.** Not the summaries. The value is in where they
diverge, and divergence shows up in the middle, not the intro.

**5. Synthesize (`03-synthesis.md`) with the fault-line format:**

```
# Council synthesis — <project>

## Consensus (weak evidence — same training corpus, same blind spots)
- ...

## Fault lines
| # | Question | MELCHIOR-1 | BALTHASAR-2 | CASPER-3 | Ruling | Why |
|---|----------|------------|-------------|----------|--------|-----|

## Assumptions none of them questioned
- ...   <- the most dangerous list; read it twice

## What I am adding from fleet knowledge they do not have
- ...
```

Rules for synthesis:

- **Agreement is not validation.** Three models trained on the same internet agreeing means "the consensus
  answer" — the same answer one model would have given, at triple the price. Record it as weak evidence.
- **Never average.** Where they split, resolve with evidence or escalate to the owner. A smoothed plan
  throws away the thing the council was paid for.
- **Never pick the most fluent.** Fluency correlates with training, not correctness.
- **Name what they all missed.** Shared blind spots are the ones that survive review.

**5b. Adversarial pass (mid-stage, before the runbook).** Hand `03-synthesis.md` to a non-drafting adversarial seat with one mandate: attack the synthesis, not the drafts. The reviewer must (a) state the strongest case for the losing draft's backbone in one paragraph, (b) name every point the synthesis overrode and whether the stated reason survives contact, (c) list what the synthesis asserted that none of the three drafts supports. No rewrite, no vote, one page, appended as `## Adversarial pass` to `03-synthesis.md`. The synthesizer answers every point in one line — accept and amend, or overrule with the evidence — before the runbook is written. A silent acceptance is not a disposition.

**6. Write the runbook (`04-runbook.md`).** Phases, each with: owner (named crew member), dependencies,
verification that proves the phase actually finished, and rollback. Apply the second-run test: *another
agent must be able to run this without me.* If they cannot, the runbook is a strategy essay in disguise.

**7. Executability review before dispatch.** Hand `04-runbook.md` to one crew member who did not draft it.
They answer one question: *can this be run as written, and where does it break first?* Not a strategy
review — a feasibility check. Their answer goes in the runbook, not in the conversation.

- **Re-verify the reviewer's factual claims against live state before folding them in.** A crew member will
  often check an export or an earlier audit instead of the running system, and report stale counts and
  cadences with full confidence. On 2026-12-07 three of four such numeric claims were wrong (job count, a
  cadence, a delivery mode), while every structural criticism — a dangling phase reference, an undersized
  effort estimate, an ownership split that hid a config edit, a verification that could not be performed —
  was right. Fold in the structure, re-check the numbers, and record which was which.
- **Require the reviewer to name the first step that cannot execute, including a missing transport or
  permission.** A syntax-only review passes a plan whose first probe has nothing to talk to: on 2026-12-08
  the crew reviewer found Grok Bot exposed no local API at all, which none of the three seats had checked,
  and the whole build was blocked one phase earlier than the plan assumed.

**7b. Gate loop.** Expect several rounds, not one — six on 2026-12-08 before PASS, objections
10 → 6 → 4 → 3 → 2. Each fix creates the next defect; answer with a fix or a written overrule, never an
argument. Keep a round-by-round objection → disposition table at the top of the artifact so the gate can
see the delta without diffing two versions. A PASS certifies only the decisions and phases it names; fold
the gate's advisory items into the phase where each becomes blocking, not into the header. **The header is
the author's claim, not the gate's:** state the current round and "not certified" until the gate returns PASS,
and never write "gate complete" or "all objections cleared" before it does — a pre-claimed pass is itself
an objection and costs a round.

**8. Log cost (`05-cost.md`).** Per seat: designation, requested alias, resolved concrete model, thinking level passed on the spawn, wall time, token usage from `session_status`, and any retries. Aliases drift — `~...-latest` can resolve to a different concrete model between runs — so record what actually answered, not what you asked for. Total, plus what the same work would have cost on the default model. This is what keeps the council a deliberate instrument rather than a habit.

## Output schema for each seat

```json
{
  "type": "object",
  "required": ["phases", "risks", "assumptions", "replicability"],
  "properties": {
    "phases": {"type": "array", "items": {"type": "object", "required": ["name", "steps", "verification"], "properties": {
      "name": {"type": "string"}, "owner_type": {"type": "string"},
      "steps": {"type": "array", "items": {"type": "string"}},
      "verification": {"type": "string"}, "dependencies": {"type": "array", "items": {"type": "string"}}
    }}},
    "risks": {"type": "array", "items": {"type": "object", "required": ["risk", "mitigation"], "properties": {"risk": {"type": "string"}, "mitigation": {"type": "string"}}}},
    "assumptions": {"type": "array", "items": {"type": "string"}},
    "replicability": {"type": "string", "description": "What becomes a reusable template, and who can run it without the orchestrator."},
    "rejected_options": {"type": "array", "items": {"type": "string"}}
  }
}
```

## Failure modes

- **Council as procrastination** — convening instead of deciding. If the plan is already clear, write it.
- **Council as authority** — "three models agreed" is not evidence, it is three samples from correlated
  priors. Never cite agreement to settle a disagreement with a specialist.
- **Council as cover** — a bad plan with three signatures. The owner approved the spend, not the plan; I
  still own the plan.
- **Model drift** — a seat's model upgrades silently between runs. Record the exact model string in the
  brief.
- **Context starvation** — a pack without prior failures produces drafts that repeat them.
- **Mythology as method** — treating the MAGI names as role assignments. The seats are interchangeable
  model families; the names exist so a run can be cited, not so a personality can be inferred.

## Relationship to the gate

The council is upstream of the gate and does not replace it. Council drafts plan *intent*; The gate still checks
*finished work*; a specialist's objection is still an input I weigh, not a veto. When the council and a
specialist disagree, the specialist usually has information the council lacks — read both before ruling.
