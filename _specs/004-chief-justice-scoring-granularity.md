# Spec 004: Refine Chief Justice Scoring Granularity

## Problem

The Chief Justice produces only 3 possible `final_score` values via `VERDICT_SCORE_0_10`:

```python
VERDICT_SCORE_0_10 = {VERDICT_FAIL: 2.0, VERDICT_PARTIAL: 5.0, VERDICT_PASS: 8.0}
```

These map to the 1-5 rubric scale as:
- FAIL -> 2.0 -> **1/5**
- PARTIAL -> 5.0 -> **3/5** (always, regardless of how close to PASS)
- PASS -> 8.0 -> **4/5** (never 5/5)

### Consequences

1. **A criterion can never score 5/5.** Even unanimous high scores (Prosecutor=9, Defense=10, TechLead=10) produce PASS -> 8.0 -> 4/5.
2. **A criterion can never score 2/5.** PARTIAL always maps to 3/5, even if weighted score is barely above the partial threshold.
3. **Judge nuance is erased.** Three judges carefully scoring 0-10 get collapsed into a 3-valued verdict, then expanded back to 1-5 via a fixed mapping. The weighted average is discarded.

### Example from Self-Audit Report

Git Forensic Analysis: Prosecutor=2, Defense=10, TechLead=10.
- Weighted average: (2*1.2 + 10*0.9 + 10*1.5) / (1.2+0.9+1.5) = 26.4/3.6 = 7.33
- Dissent triggered (variance 8 >= threshold 3)
- Despite evidence_strong, verdict = PARTIAL (dissent downgrade)
- Final score: 5.0 -> **3/5**

But the weighted score of 7.33 suggests ~4/5 on the rubric. The coarse mapping loses this.

## Fix

### Replace Fixed Verdict Scores with Weighted-Average-Based Scores

Instead of mapping verdict to a fixed score, use the actual weighted average from `functionality_weight()` to compute the 1-5 score, then let the verdict (PASS/PARTIAL/FAIL) act as a cap/floor:

```python
def _compute_final_score_1_5(verdict: str, weighted_score_0_10: float) -> int:
    """Map weighted judge score to 1-5, constrained by verdict.
    
    PASS:    score 3-5 (minimum 3, based on weighted average)
    PARTIAL: score 2-4 (minimum 2, maximum 4)
    FAIL:    score 1-2 (maximum 2)
    """
    raw_1_5 = max(1, min(5, round((weighted_score_0_10 / 10.0) * 5)))
    
    if verdict == VERDICT_PASS:
        return max(3, raw_1_5)  # PASS is at least 3/5
    elif verdict == VERDICT_PARTIAL:
        return max(2, min(4, raw_1_5))  # PARTIAL is 2-4
    else:  # FAIL
        return min(2, raw_1_5)  # FAIL is at most 2/5
```

### Update `_synthesize_criterion()` to Store Weighted Score

Pass `weighted` through to `CriterionResult.final_score` instead of the fixed `VERDICT_SCORE_0_10` value:

```python
# Replace:
score_0_10 = VERDICT_SCORE_0_10.get(verdict, 2.0)

# With:
score_1_5 = _compute_final_score_1_5(verdict, weighted)
```

### Update CriterionResult to Use 1-5 Directly

Change `CriterionResult.final_score` from a 0-10 float to a 1-5 int (or keep float but interpret as 1-5). Update `report_serializer.py` to skip the `_score_1_to_5()` conversion for criterion scores since they're already on the 1-5 scale.

## Files to Change

- `src/nodes/justice.py`:
  - Add `_compute_final_score_1_5()`.
  - Update `_synthesize_criterion()` to use it.
  - Remove `VERDICT_SCORE_0_10` constant.
- `src/report_serializer.py`:
  - Update `serialize_report_to_markdown()` to use `c.final_score` directly (already 1-5).
  - Keep `_score_1_to_5()` only for judge opinion display.

## Testing

- Self-audit: Git Forensic Analysis (14 commits, strong evidence) should score 4/5 or 5/5, not 3/5.
- Peer audit: Weak criteria should score 1/5 or 2/5 (not always 1/5).
- Verify that PASS criteria with unanimous high scores can achieve 5/5.
