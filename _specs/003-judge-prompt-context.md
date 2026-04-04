# Spec 003: Improve Judge Prompt Context and Criterion-Specific Evidence

## Problem

Three issues reduce judge scoring accuracy:

### Issue A: Rubric Context Truncated to 600 Characters

In [judges.py:235](src/nodes/judges.py#L235):

```python
rubric_summary = str(rubric_dimensions)[:600] if rubric_dimensions else "General audit criteria."
```

`str(rubric_dimensions)` serializes the entire list of 10 dimension dicts to a Python repr string, then truncates to 600 chars. This means judges only see the first ~1-2 criteria's raw dict repr. Most criterion-specific `forensic_instruction`, `success_pattern`, and `failure_pattern` are invisible to the judge.

### Issue B: All Evidence Shown for Every Criterion

In `_run_all_criteria_for_judge()`, each criterion evaluation sends the full evidence blob. A judge evaluating `theoretical_depth` sees all repo evidence (graph structure, git history, state management) which dilutes focus and wastes context.

### Issue C: Evidence Content Truncated to 1200 Characters

In [judges.py:95](src/nodes/judges.py#L95):

```python
if e.content:
    parts.append(f"  content: {e.content[:1200]}")
```

Critical evidence like the full git log (commit list) or state.py snippet gets cut at 1200 chars, potentially hiding the most important details.

## Impact

- Judges produce scores based on incomplete rubric context and diluted evidence.
- The Prosecutor scores harshly because it can't see the success_pattern that evidence satisfies.
- The Defense argues generically because it doesn't see criterion-specific expectations.

## Fix

### Fix A: Pass Full Criterion Context to Each Judge Invocation

In `_run_judge()`, when `criterion_id` is provided, extract and pass the full dimension object:

```python
# In _run_judge, build rubric_summary from the specific dimension
if criterion_id and rubric_dimensions:
    dim = next((d for d in rubric_dimensions if d.get("id") == criterion_id), None)
    if dim:
        rubric_summary = (
            f"Criterion: {dim.get('name', criterion_id)}\n"
            f"Success pattern: {dim.get('success_pattern', 'N/A')}\n"
            f"Failure pattern: {dim.get('failure_pattern', 'N/A')}\n"
            f"Forensic instruction: {dim.get('forensic_instruction', 'N/A')}"
        )
```

This gives each judge the exact rubric expectations for the criterion being evaluated.

### Fix B: Filter Evidence by Criterion Relevance

Add a criterion-to-evidence mapping (similar to Spec 002) and filter evidence in the prompt:

```python
def _evidence_for_criterion(evidences: dict, criterion_id: str) -> str:
    """Return only evidence relevant to this criterion, plus a brief summary of other evidence."""
    relevant_goals = CRITERION_TO_EVIDENCE_GOALS.get(criterion_id, [])
    relevant_parts = []
    other_parts = []
    for source, items in (evidences or {}).items():
        for i, e in enumerate(items):
            line = f"[{source}#{i}] goal={e.goal!r} found={e.found} ..."
            if any(g in e.goal.lower() for g in [criterion_id.replace("_", " "), *relevant_goals]):
                relevant_parts.append(line + f"\n  content: {e.content[:2000]}")
            else:
                other_parts.append(line)  # summary only, no content
    # Show relevant evidence in full, other evidence as context-only summaries
    ...
```

### Fix C: Increase Content Limit for Relevant Evidence

For the primary evidence matching the criterion, increase the content limit to 2500 chars. For secondary evidence, keep 800 chars.

## Files to Change

- `src/nodes/judges.py`:
  - `_run_judge()`: Build criterion-specific rubric_summary from the dimension object.
  - `_evidence_for_prompt()`: Accept optional `criterion_id` to prioritize relevant evidence.
  - `_run_all_criteria_for_judge()`: Pass dimension metadata to `_run_judge()`.

## Testing

- Run self-audit and compare judge arguments before/after.
- Verify judges reference specific success/failure patterns from the rubric.
- Check that Prosecutor cites the correct failure_pattern when scoring low.
