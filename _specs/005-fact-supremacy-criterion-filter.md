# Spec 005: Scope fact_supremacy to Criterion-Relevant Evidence

## Problem

The `fact_supremacy()` function in [justice.py:82-99](src/nodes/justice.py#L82-L99) iterates over **all** evidence across all sources to determine if evidence supports or contradicts the current criterion:

```python
def fact_supremacy(opinions, evidences):
    for _source, items in (evidences or {}).items():
        for e in items:
            if e.goal and e.found and e.confidence >= 0.6:
                found_any = True
                all_fail_evidence = False
```

This means that when synthesizing `swarm_visual` (diagram analysis), the function sees positive evidence from `repo_file_list` (repo has files) and concludes `found_any=True`, `all_fail_evidence=False`. The actual diagram evidence may show `found=False` (no images extracted), but the function never triggers the FAIL override because unrelated evidence satisfies the check.

### Consequence

- `fact_supremacy` never returns a FAIL verdict because there's always some positive evidence from other criteria.
- The function is effectively a no-op, deferring entirely to weighted scores.
- The "Rule of Evidence" from the rubric synthesis_rules is not enforced: *"If the Defense claims 'Deep Metacognition' but the RepoInvestigator found no supporting code, the Defense is overruled."*

## Fix

### Filter Evidence by Criterion Before Applying fact_supremacy

Pass `criterion_id` to `fact_supremacy()` and only consider evidence whose goal matches:

```python
def fact_supremacy(
    criterion_id: str,
    opinions: list[JudicialOpinion],
    evidences: dict[str, list[Evidence]],
) -> tuple[str, str]:
    """Evidence overrides conflicting opinions — scoped to this criterion only."""
    expected_goals = CRITERION_TO_EVIDENCE_GOALS.get(criterion_id, [criterion_id])
    
    relevant_evidence: list[Evidence] = []
    for _source, items in (evidences or {}).items():
        for e in items:
            if not e.goal:
                continue
            goal_norm = e.goal.replace("_", " ").lower().strip()
            if any(goal_norm == eg.replace("_", " ").lower().strip() for eg in expected_goals):
                relevant_evidence.append(e)
    
    if not relevant_evidence:
        return "", ""  # No relevant evidence; defer to judges
    
    found_any = any(e.found and e.confidence >= 0.6 for e in relevant_evidence)
    all_fail = all(not e.found for e in relevant_evidence)
    
    if all_fail:
        return VERDICT_FAIL, (
            "Rule of Evidence: detectives found no supporting evidence "
            f"for '{criterion_id}'; Defense overruled."
        )
    if not found_any:
        return "", ""  # Evidence exists but low confidence; defer
    return "", ""  # Positive evidence found; no override needed
```

### Reuse CRITERION_TO_EVIDENCE_GOALS from Spec 002

This spec depends on the mapping introduced in Spec 002. Both should share the same constant.

## Files to Change

- `src/nodes/justice.py`:
  - Update `fact_supremacy()` signature to accept `criterion_id`.
  - Filter evidence by criterion using `CRITERION_TO_EVIDENCE_GOALS`.
  - Update `_synthesize_criterion()` to pass `criterion_id` to `fact_supremacy()`.

## Testing

- Self-audit with no PDF: `theoretical_depth` and `report_accuracy` criteria should get FAIL from fact_supremacy (no doc evidence).
- Self-audit with PDF + repo: `swarm_visual` with no images should get FAIL, not PARTIAL.
- Criteria with strong matching evidence should not be affected.
