# Spec 002: Fix Evidence-to-Criterion Matching in Synthesis

## Problem

The Chief Justice's `_synthesize_criterion()` in [justice.py:295-308](src/nodes/justice.py#L295-L308) uses fuzzy string matching to determine if evidence is "strong" for a given criterion. This matching is unreliable because detective evidence goals don't consistently match rubric criterion IDs.

### Mismatches Found

| Criterion ID (rubric) | Evidence goal (detective) | Match? |
|---|---|---|
| `git_forensic_analysis` | `"git_forensic_analysis"` | Exact |
| `state_management_rigor` | `"state_management_rigor"` | Exact |
| `graph_orchestration` | `"graph orchestration"` (space, not underscore) | Partial only |
| `safe_tool_engineering` | `"safe_tool_engineering"` | Exact |
| `structured_output_enforcement` | `"structured_output_enforcement"` | Exact |
| `judicial_nuance` | `"judicial_nuance"` | Exact (but currently broken by Spec 001 bug) |
| `chief_justice_synthesis` | `"chief_justice_synthesis"` | Exact |
| `theoretical_depth` | `"theoretical depth"` (space) | Partial only |
| `report_accuracy` | `"report accuracy (paths)"` (suffix) | Partial only |
| `swarm_visual` | `"diagram architecture"` | **No match at all** |

### Current Matching Logic (justice.py:300-308)

```python
goal_normalized = e.goal.replace("_", " ").replace("-", " ").lower().strip()
if goal_normalized == cid_normalized:  # exact
    ...
elif cid_normalized in goal_normalized or goal_normalized in cid_normalized:  # partial
    ...
```

The partial match works for `theoretical_depth` -> `"theoretical depth"` (because normalization replaces underscores with spaces). But it **fails** for:
- `swarm_visual` vs `"diagram architecture"` — no substring overlap after normalization.
- `report_accuracy` vs `"report accuracy (paths)"` — only works because `"report accuracy"` is a substring.

### Consequence

When `evidence_strong` is incorrectly `False`, the variance_re_evaluation function downgrades PASS to PARTIAL under dissent. This is the primary cause of inflated PARTIAL verdicts in the self-audit report.

## Fix

### Option A: Canonical Evidence Goal Mapping (Recommended)

Add a static mapping from criterion IDs to expected evidence goals in `justice.py`:

```python
CRITERION_TO_EVIDENCE_GOALS: dict[str, list[str]] = {
    "git_forensic_analysis": ["git_forensic_analysis"],
    "state_management_rigor": ["state_management_rigor"],
    "graph_orchestration": ["graph orchestration", "graph_orchestration"],
    "safe_tool_engineering": ["safe_tool_engineering"],
    "structured_output_enforcement": ["structured_output_enforcement"],
    "judicial_nuance": ["judicial_nuance"],
    "chief_justice_synthesis": ["chief_justice_synthesis"],
    "theoretical_depth": ["theoretical depth", "theoretical_depth"],
    "report_accuracy": ["report accuracy", "report accuracy (paths)", "report_accuracy"],
    "swarm_visual": ["diagram architecture", "swarm_visual"],
}
```

Then replace the fuzzy matching in `_synthesize_criterion()`:

```python
expected_goals = CRITERION_TO_EVIDENCE_GOALS.get(criterion_id, [criterion_id])
for _source, items in (evidences or {}).items():
    for e in items:
        if not e.goal:
            continue
        goal_norm = e.goal.replace("_", " ").lower().strip()
        if any(goal_norm == eg.replace("_", " ").lower().strip() for eg in expected_goals):
            if e.found and e.confidence >= 0.8:
                evidence_strong = True
```

### Option B: Normalize Evidence Goals at Source

Change detective evidence goals to always use the rubric criterion ID format (underscore-separated). This requires changes in:
- [detectives.py:99](src/nodes/detectives.py#L99): `goal="graph orchestration"` -> `goal="graph_orchestration"`
- [detectives.py:268](src/nodes/detectives.py#L268): `goal="theoretical depth"` -> `goal="theoretical_depth"`
- [detectives.py:287](src/nodes/detectives.py#L287): `goal="report accuracy (paths)"` -> `goal="report_accuracy"`
- [detectives.py:372](src/nodes/detectives.py#L372): `goal="diagram architecture"` -> `goal="swarm_visual"`

**Recommendation**: Do both. Option B for new consistency, Option A as a safety net.

## Files to Change

- `src/nodes/justice.py`: Add `CRITERION_TO_EVIDENCE_GOALS` mapping; refactor evidence_strong computation.
- `src/nodes/detectives.py`: Normalize evidence goal strings to match criterion IDs.

## Testing

- Run self-audit; confirm `evidence_strong=True` for criteria where detectives found positive evidence.
- Verify that criteria previously marked PARTIAL (e.g., Git Forensic Analysis with 14 commits) now receive PASS when evidence is strong and weighted score is high.
