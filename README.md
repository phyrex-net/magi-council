# Three families, one plan

*A council of three frontier models produces one plan. The plan is better for having been argued over. The part everyone quotes afterward is the weakest thing it produces.*

![Three families, one plan](assets/header.png)

## Thesis

A council of three frontier models, from three different families, makes one plan — and the plan is better for having been fought over. But what people quote afterward is that all three agreed. That is the weakest evidence the method generates. Three models trained on the same internet returning the same answer is one answer at triple price.

That is worth noticing, because agreement is the cheapest output in the room and the easiest to mistake for a result. Where they agree, you spent three calls to hear one answer.

Where the council earns its cost is where the seats split, and in the assumptions none of them thought to question. Those are the two outputs you cannot get from a single model.

## Method, in five beats

**1. A gate, not a habit.** The owner approves this project specifically. The shape is novel enough that no template covers it. A one-page brief exists, with a definition of done, a ceiling, and an out-of-scope list (`magi-council/SKILL.md`, 2026-12-09).

**2. A context pack, not a prompt.** Crew capability, what exists to reuse, the constraints — and the section that matters most: prior attempts and how they failed. A pack without failures produces drafts that repeat them (same file).

**3. Three short, independent drafts.** Same task, different model, isolated context, no execution authority, and a hard instruction to write the file before doing anything else. Isolation is the point: a seat that can read the others' drafts is not a second opinion.

**4. Synthesis by fault line.** Not an average, not the most fluent answer. A table: the question, each seat's position, the ruling, and why — plus a list of what all three missed, which is the most dangerous page in the run (same file). The table is the artifact. The prose around it is commentary.

**5. An adversarial finish.** A runbook with owner, dependency, verification and rollback per phase; an executability review by someone who did not draft it; then the gate. Six rounds on 2026-12-08, objections falling 10 → 6 → 4 → 3 → 2 (`magi-council/SKILL.md`, 2026-12-09).

## Three failure modes, with dates

**1. The seat that reasons and never writes.** On 2026-12-06, four seat attempts failed: two families burned their entire output budget and never called the deliverable tool — twice each. It recurred on 2026-12-08, when one seat wrote headers only and its verdict had to be recovered from its closing message (`council/grok-interop/03-synthesis.md`, 2026-12-08). The fix that likely did it, on 2026-12-07, was procedural: call the draft tool before reading the pack. All three produced artifacts first try (`council/fleet-audit/05-cost.md`, 2026-12-07).

**2. Consensus can be right about architecture and wrong about the first step.** On 2026-12-08 two of the three seats put a desktop bridge first, the third wanted a public webhook first, and all three plans assumed the bridge would work. None checked whether the target application exposed a local API. It does not: no TCP listener, no HTTP port, only an Electron socket. The first executable step turned out to be a permission decision only the owner could make, not code (`council/grok-interop/03-synthesis.md`, post-synthesis, 2026-12-08). Agreement is not feasibility.

The same guard covers the reviewer. On 2026-12-07, three of four numeric claims from a crew reviewer were wrong while every structural criticism was right — so re-verify the numbers and fold in the structure (`magi-council/SKILL.md`, 2026-12-09). Both are one failure: nobody checked the running system, and the thing that sounded settled was the thing that was not.

**3. Drift and unrecordable cost.** Requested aliases resolved to different concrete models mid-run on 2026-12-08 — all three (`council/grok-interop/05-cost.md`, 2026-12-08) — and two of three on 2026-12-07 (`council/fleet-audit/05-cost.md`). The 12-08 token cost was not recoverable once the sessions settled. It stands as an estimate of ≤$3, unverified, against $1.03 measured on 2026-12-07. A method that cannot price its own runs becomes a habit.

## Closing

The council buys disagreement, and a record of what nobody thought to check. It buys no truth and no execution. The plan still needs a named owner per phase, a failing-first test, and a specialist empowered to say no.

Where three models agree, the honest reading is one of two things: the question was easy, or all three shared the blind spot.

Publishing the method means publishing the failures that shaped it. Those are the useful part, and they are the part most writeups leave out.

---

*Unverified figures are marked. No client or fleet identifiers appear here.*
