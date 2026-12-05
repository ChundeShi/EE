# AMD-001 — Decision Closure (Axiom 11)

**Status:** ADOPTED
**Date:** 2026-12-04
**Class:** 2 (human-gated) — adds an axiom to the method; does not touch L0/MSC, the Preset Membrane or any recorded result
**Instruction:** Governor, 2026-12-04 — "按建议 E-1 新增 Axiom 11 决策收口"
**Affects:** [`EE.md`](../EE.md) §3 Part II, §5 EEPM note; the loop harness `ee_next.py` `lint`, `add`, `close`

---

## 1. The defect this closes

`EE.md` v1.0 models the process as VARIATE → EVALUATE → VERIFY → SELECT → RETAIN. Every node
optimises; none concludes. Axiom 5 places the human as a **veto**, never as a **deadline**. So a
loop facing a saturated objective does what the method predicts — "the only legal move is ask" —
and then nothing obliges the ask to happen.

Measured on 2026-12-04, before this amendment:

| Observation | Value |
|---|---|
| Loop items closed in ~36 h | 24 |
| Decisions filed in the same window | **0** |
| Outstanding Governor items | one proposed costed decision, one draft decision, one architecture decision never drafted |
| Consecutive analyses on one axis with no decision | three consecutive analyses on a single decision axis, none decision-bearing |

The last row is not a discipline failure. Each of those analyses is axiom-compliant: Axiom 8 rewards
verifier fidelity and has no upper bound, so fidelity was bought until the item's own author
described the work as *"a trace, not a computation"*. The method had no word for "this precision is
sufficient", and — more importantly — no rule that converts a terminal analysis into a decision.

## 2. The rule

> **Axiom 11: Decision Closure.** *A loop that can no longer change a recorded number must produce a
> decision.* When `n` consecutive items on one decision axis yield no change to a REGULATED- or
> DERIVED-keyed quantity, the next item on that axis is a **decision draft**, not an analysis.
> `n = 2`.

Operational definitions, so the rule is checkable rather than rhetorical:

- **Axis** — the decision a loop is trying to move (e.g. `power-architecture`, `structural-section`,
  `drawing-release`). Declared per agenda item as `axis`; items without it are not judged.
- **Decision draft** — a decision document naming ≥ 2 options, a criteria matrix, an evidence grade and a
  reopen condition (per the programme's decision-draft spec). Cited in the close record as `decision: DEC-0xx`.
- **Consecutive** — consecutive *on the axis*, ignoring interleaved items on other axes. An item on
  a different axis does not reset the count, because it does not answer the blocked question.
- **Counts as a change** — a new or amended row in the sizing registry, a new decision record, or a
  change to a gene/geometry value that a verifier re-ran against.

## 3. What this amendment does not do

- It does **not** authorise an agent to sign a decision. Axiom 5 and the programme spec still hold:
  architectural decisions go to the Governor. The rule only forces the *draft* to exist, and forces
  the loop to stop manufacturing inputs for a decision nobody has written down.
- It does **not** retire Axiom 8. Fidelity still gates selection. It adds only the missing ceiling:
  fidelity is bought up to the point where the pending decision flips, and no further. (That
  counterweight is E-2 / AMD-002 and is **not** part of this amendment.)
- It is **not retroactive.** Closes dated before 2026-12-04 are history; per programme policy they
  are retained and not rewritten.

## 4. Acceptance instrument

Implemented in `ee_next.py`:

1. `add --axis <name>` records the axis on new agenda items.
2. `close --decision DEC-0xx` writes `decision: DEC-0xx` into the ledger record.
3. `lint` fails (exit 1) when two consecutive DONE closes dated ≥ 2026-12-04 share an axis and
   neither record cites a decision id.

Test cases that must hold:

| Case | Ledger / agenda | Expected |
|---|---|---|
| A | two same-axis closes, neither cites a decision id, both on/after 2026-12-04 | **FAIL** naming both ids and the axis |
| B | same, but the second cites a decision id | PASS |
| C | two same-axis closes dated 2026-12-03 | PASS (not retroactive) |
| D | two different-axis closes, neither cites a DEC | PASS |

## 5. Reopen conditions

1. Two consecutive items on one axis cannot produce a DEC because the axis is **not decidable by
   the programme** (e.g. waits on an external supplier or Legal) — then the axis must be recorded
   as blocked with the external dependency named, not silently re-analysed.
2. The `n = 2` threshold proves to fire on legitimately independent items that merely share a
   label. Remedy: refine the axis granularity, not the axiom.
3. Experience shows decisions are drafted but never decided (draft-latency replaces
   analysis-latency). That is a Governor-queue problem and moves to a separate amendment on
   decision-latency budgets; it is out of scope here.

---

**Author:** engineering agent (acting as author)
**Governor instruction:** 2026-12-04, in-session, E-1
**Note on signing:** this amendment was instructed and is self-executed by a single actor. Per the
programme spec's signing rules the single-actor declaration is recorded here and in the programme
journal rather than implied.
