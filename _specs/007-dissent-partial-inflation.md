# Spec 007: Fix Dissent-Driven PARTIAL Inflation

## Problem

The current system systematically inflates PARTIAL verdicts. In the self-audit report, 2 out of 10 criteria received PARTIAL despite strong evidence and high weighted scores. Root cause analysis:

### The Dissent Cascade

1. **Prosecutor scores too low by design.** The Prosecutor prompt says "Give low scores (0-4) when evidence is absent, weak, or contradicts the criterion." In practice, the Prosecutor gives 1-4 even when evidence is complete, because it interprets "vague commit messages" or "truncated snippet" as weakness.

2. **Dissent triggers easily.** With `VARIANCE_HIGH_THRESHOLD = 3`, a typical split of Prosecutor=3, Defense=9, TechLead=8 (variance=6) triggers dissent.

3. **Dissent downgrades PASS to PARTIAL.** In `variance_re_evaluation()` at [justice.py:147-150](src/nodes/justice.py#L147-L150):
   ```python
   if dissent:
       if weighted_score >= pass_thresh:
           if evidence_strong:
               return VERDICT_PASS, "..."
           return VERDICT_PARTIAL, "Dissent among judges; downgraded to PARTIAL despite weighted pass."
   ```
   When `evidence_strong` is `False` (due to Spec 002 matching bug), the criterion gets PARTIAL even with a weighted score of 7+.

4. **Result**: Nearly every criterion has Prosecutor=2-4, Defense=8-10, TechLead=7-9. Variance is almost always >= 3. Every criterion hits the dissent path. Without `evidence_strong=True`, they all get PARTIAL.

### The Combined Effect

Specs 002 (evidence matching) and this spec together explain why the self-audit shows PARTIAL for criteria that clearly pass: broken evidence matching prevents `evidence_strong=True`, and the dissent cascade converts every high-scoring criterion to PARTIAL.

## Fix

### Fix A: Implement Spec 002 First (Critical Dependency)

Fixing evidence-criterion matching (Spec 002) will correctly set `evidence_strong=True` for most criteria, which already allows `variance_re_evaluation()` to return PASS despite dissent. This alone should resolve most PARTIAL inflation.

### Fix B: Raise Variance Threshold from 3 to 4

The Prosecutor is designed to score 0-4 and the Defense 6-9. A 3-point gap between them is expected by design, not a signal of genuine disagreement. The dissent threshold should reflect genuine judicial conflict, not the inherent persona spread.

```python
VARIANCE_HIGH_THRESHOLD = 4  # Was 3; matches the designed persona spread
```

The rubric JSON `synthesis_config.variance_threshold` should also update from 3 to 4.

### Fix C: Weight-Aware Dissent Resolution

Instead of a binary "dissent -> downgrade" rule, scale the downgrade by how far the weighted score exceeds the threshold:

```python
if dissent:
    if weighted_score >= pass_thresh:
        if evidence_strong:
            return VERDICT_PASS, "Strong evidence overrides dissent (fact supremacy)."
        # Soft downgrade: only PARTIAL if weighted is barely above threshold
        margin = weighted_score - pass_thresh
        if margin >= 1.5:  # Comfortable margin
            return VERDICT_PASS, "Weighted score significantly above threshold despite dissent."
        return VERDICT_PARTIAL, "Dissent with narrow margin; downgraded to PARTIAL."
```

### Fix D: Calibrate Prosecutor Scoring Range in Prompt

Adjust the Prosecutor prompt to score 2-6 (not 0-4) when evidence partially supports the criterion. Currently the prompt says "Give low scores (0-4) when evidence is absent, weak, or contradicts." This conflates "absent" (should be 0-1) with "weak" (should be 3-4):

```python
PROSECUTOR_SYSTEM = (
    "You are the Prosecutor -- a strict, adversarial auditor. "
    "...
    "Score 0-2 when evidence is absent or directly contradicts the criterion. "
    "Score 3-5 when evidence partially supports but has clear gaps or weaknesses. "
    "Score 6-8 only when evidence is comprehensive with minor issues. "
    "Score 9-10 only when evidence is flawless and exceeds all expectations. "
    ...
)
```

This reduces the persona spread without changing the adversarial philosophy.

## Files to Change

- `src/nodes/justice.py`: Raise `VARIANCE_HIGH_THRESHOLD` to 4; add margin-aware dissent resolution.
- `src/nodes/judges.py`: Recalibrate Prosecutor scoring guidance in `PROSECUTOR_SYSTEM`.
- `rubric/week2_rubric.json`: Update `synthesis_config.variance_threshold` from 3 to 4.

## Dependencies

- **Spec 002** (evidence matching) must be implemented first. It resolves the majority of PARTIAL inflation by enabling `evidence_strong=True`.
- **Spec 004** (scoring granularity) interacts with this spec. Both affect final 1-5 scores.

## Testing

- Self-audit: Git Forensic Analysis (14 commits) should score PASS 4/5+, not PARTIAL 3/5.
- Self-audit: State Management Rigor (TypedDict + reducers present) should score PASS 4/5+.
- Peer audit with genuinely weak criteria should still get FAIL or low PARTIAL.
- Count of PARTIAL verdicts should decrease for repos with strong evidence.
