# Spec 001: Fix Undefined `root` Variable in repo_detective

## Problem

In [detectives.py:208](src/nodes/detectives.py#L208), the variable `root` is used but never defined in scope:

```python
judges_path = root / "src" / "nodes" / "judges.py"
```

This causes a `NameError` at runtime, silently swallowed by the `except Exception: pass` block at line 226. As a result, **judicial_nuance evidence is never collected** by the RepoInvestigator. Judges evaluating the `judicial_nuance` criterion receive no repo-level evidence about judge persona distinctness, leading to unreliable scores.

## Impact

- **Criterion affected**: `judicial_nuance` (Judicial Nuance and Dialectics)
- **Severity**: High. Missing evidence means judges guess rather than evaluate facts.
- **Current behavior**: The `except Exception: pass` silences the `NameError`; no evidence is appended for `judicial_nuance`.
- **Expected behavior**: Evidence about judge persona prompts (Prosecutor, Defense, TechLead) should be collected from the target repo's `src/nodes/judges.py`.

## Fix

In [detectives.py:208](src/nodes/detectives.py#L208), define `root` before use:

```python
# Before:
judges_path = root / "src" / "nodes" / "judges.py"

# After:
root = Path(repo_path)
judges_path = root / "src" / "nodes" / "judges.py"
```

## Files to Change

- `src/nodes/detectives.py` line 208: Add `root = Path(repo_path)` before the `judges_path` assignment.

## Testing

- Run the auditor against its own repo (`--repo <self-repo-url>`).
- Verify that `evidences["repo"]` contains an Evidence object with `goal="judicial_nuance"`.
- Confirm the evidence `found` field correctly reflects whether distinct judge personas exist.
