# Spec 008: Remove Cite Validation Fallback That Preserves Hallucinated Refs

## Problem

In [judges.py:201](src/nodes/judges.py#L201), when all cited_evidence refs fail validation, the function falls back to keeping the first 3 refs anyway:

```python
return valid if valid else list(cited[:3])  # Fallback: keep first 3 if all fail
```

This means judges can cite completely fabricated evidence references (e.g., `repo#99`, `docs#5` when only `docs#0-1` exist) and they'll appear in the final report as if they were real.

## Impact

- Report consumers see cited evidence that doesn't exist, undermining trust.
- The Prosecutor's "Hallucination Liability" rule is violated by the system itself.
- Report accuracy is degraded.

## Fix

Return an empty list when no refs validate. Add a marker so the report shows "no valid citations":

```python
def _validate_cited_refs(cited: list[str] | None, evidence_text: str) -> list[str]:
    if not cited:
        return []
    valid: list[str] = []
    for ref in cited:
        if f"[{ref}]" in evidence_text or ref in evidence_text:
            valid.append(ref)
        else:
            logger.debug("Cite validation: dropped invalid ref %r", ref)
    return valid  # No fallback; return only validated refs
```

## Files to Change

- `src/nodes/judges.py`: Remove the `list(cited[:3])` fallback in `_validate_cited_refs()`.

## Testing

- Run audit and verify no hallucinated refs appear in the report.
- Check that judges with valid citations still show them.
