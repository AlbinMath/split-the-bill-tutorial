# Split the Bill (Tutorial) — Submission Result

- **Problem**: [Split the Bill (Tutorial)](https://leetcode.com/project/?detail=split-the-bill)
- **Report**: [Submission Report (`exczqj`)](https://leetcode.com/project/split-the-bill/report/exczqj/)
- **Language / Runtime**: Python 3.11
- **Submitted**: Nov 28, 2026 at 19:40
- **Time Spent**: 6m 46s
- **Agent Exchanges**: 6 (Model: `leetcode/deepseek-flash`)
- **Overall Score**: **92 / 100 pts**

---

## Summary

> Your submission passes all hidden tests, with integer half-up tipping and an explicit `divmod` remainder split that matches the rule you chose. Your strongest work is the decision-making: you stated the tip rule, diagnosed the dropped remainder, and picked the leftover-cent order yourself. The one thing to improve is your design reasoning answer, which explains the mechanics but omits why the rule is fair and how it compares with an alternative.

---

## Score Breakdown

| Category | Score | Weight | Notes |
| --- | --- | --- | --- |
| **Code behavior** | **50 / 50** | 50% | 10 of 10 bill-splitting behavior tests passed |
| **Code quality** | **18.4 / 20** | 20% | Short, explicit functions with local state and auditable remainder logic |
| **Judgment & direction** | **9 / 10** | 10% | Clearly directed tip rounding, remainder diagnosis, and distribution order |
| **First-hand verification** | **7.2 / 10** | 10% | Verified failing and passing public tests (`bash .theia/run_tests.sh`) |
| **Design reasoning** | **7 / 10** | 10% | Q1 scored 70 / 100 (mechanics & determinism stated; fairness/sum/trade-offs omitted) |
| **Total** | **92 / 100** | **100%** | |

### Score Graph

```mermaid
xychart-beta
    title "Split the Bill (Tutorial) — Score Breakdown (%)"
    x-axis ["Code behavior", "Code quality", "Judgment & direction", "First-hand verification", "Design reasoning"]
    y-axis "Score (%)" 0 --> 100
    bar [100, 92, 90, 72, 70]
    line [100, 92, 90, 72, 70]
```

```text
Code behavior           [████████████████████] 100%  (50.0 / 50)
Code quality            [██████████████████░░]  92%  (18.4 / 20)
Judgment & direction    [██████████████████░░]  90%  ( 9.0 / 10)
First-hand verification [██████████████░░░░░░]  72%  ( 7.2 / 10)
Design reasoning        [██████████████░░░░░░]  70%  ( 7.0 / 10)
────────────────────────────────────────────────────────────────
Overall                 [██████████████████░░]  92%  (92   / 100)
```

---

## Detailed Feedback

### Code Behavior (`50 / 50 pts`)
- **Passed**: `10 / 10` (`Bill splitting behavior: 10/10`)

### Code Quality (`18.4 / 20 pts`)
- Both `apply_tip` and `split_evenly` are concise and directly express the rules they implement: integer half-up tip rounding and an explicit base/remainder split.
- State remains local with explicit remainder handling and no hidden coupling.

### Judgment & Direction (`9 / 10 pts`)
- **T+04:36**: Specified the exact tip rule (percent of subtotal, rounded half up to the nearest cent) rather than a generic implementation prompt.
- **T+05:53**: Independently diagnosed the bug in `split_evenly` (`split_evenly` loses the remainder).
- **T+06:03**: Explicitly chose the first-people distribution order instead of delegating the policy decision.

### First-Hand Verification (`7.2 / 10 pts`)
- **T+04:44**: Ran `bash .theia/run_tests.sh` after implementing `apply_tip` and observed the failing shares test before fixing `split_evenly`.
- **T+06:17**: Re-ran `bash .theia/run_tests.sh` and confirmed both public tests pass.
- **Improvement area**: Probe additional boundary and untested edge cases directly in the terminal (e.g., zero subtotal/tip, `0` total cents, `people > total_cents`, and multi-cent remainders) alongside running the public test suite.

### Design Reasoning (`7 / 10 pts` — Q1: `70 / 100 pts`)
- **Question**: *When the total does not divide evenly, who gets the leftover cents in your split, and why?*
- **Submitted Answer**:
  > The first people in the list each get one extra cent. Shares then differ by at most 1 cent, and the same input always gives the same split.
- **Feedback**:
  - Correctly identifies the receivers and connects the rule to determinism and keeping shares within 1 cent, matching `split_evenly`.
  - **Missing**:
    1. A reason tied to fairness or simplicity.
    2. An explicit statement that the shares add up to `total_cents`.
    3. A trade-off comparison against an alternative (such as giving all leftover cents to the payer, or randomizing).

---

## File Changes & Session Log

- **Modified Files** (`+5 / -4` in submitted diff):
  - [`split.py`](split.py) (`+4 / -3`) — implemented `apply_tip` and fixed `split_evenly` using `divmod`.
  - [`REFLECTION.essay`](REFLECTION.essay) (`+1 / -1`) — answered Q1 on leftover-cent distribution.

### Session Timeline (Nov 28, 2026)

1. **7:34 PM** — Activated virtual environment (`PYTHONDONTWRITEBYTECODE=1`).
2. **7:35–7:36 PM** — Reviewed `OVERVIEW.md` and `README.md` requirements.
3. **7:38 PM** — Directed `apply_tip` implementation (`(subtotal_cents * percent + 50) // 100`) and verified with `bash .theia/run_tests.sh`.
4. **7:39–7:40 PM** — Diagnosed dropped remainder in `split_evenly`, specified first-people leftover distribution, and re-ran `bash .theia/run_tests.sh` to confirm all public tests pass.
