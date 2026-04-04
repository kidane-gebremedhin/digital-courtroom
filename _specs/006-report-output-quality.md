# Spec 006: Improve Audit Report Output Quality

## Problem

The generated Markdown audit reports have several quality gaps compared to the rubric's "Executive Grade" standard (Score 5 for Report Quality):

### Issue A: Executive Summary is Generic

Current output:
> "This audit evaluated 10 criterion/criteria: 8 pass, 2 partial, 0 fail."

The rubric expects:
> "Detailed 'Remediation Plan' with specific instructions. Explains the 'Why' (referencing Dialectical Synthesis). Professional formatting."

The executive summary doesn't reference which criteria are strongest/weakest, what the key findings are, or why the overall score is what it is.

### Issue B: No repo_url or Overall Score in Report Header

The `AuditReport` model has `executive_summary`, `criterion_breakdown`, and `remediation_plan` but no `repo_url` or `overall_score`. The rubric's AuditReport schema (page 6 of the challenge doc) specifies:

```python
class AuditReport(BaseModel):
    repo_url: str
    executive_summary: str
    overall_score: float
    criteria: List[CriterionResult]
    remediation_plan: str
```

The current `AuditReport` in [state.py](src/state.py) omits `repo_url` and `overall_score`.

### Issue C: Remediation Plan Lacks Specificity

Current remediation entries are templated:
> "Address **Git Forensic Analysis**: Dissent among judges; downgraded to PARTIAL despite weighted pass. **Files to update**: /tmp/repo_tools_xxx/repo."

The rubric expects file-level instructions like:
> "In `src/graph.py`, add conditional_edges for error handling after the evidence_aggregator node. In `src/nodes/judges.py`, increase persona prompt distinctness by adding adversarial language to the Prosecutor."

### Issue D: Aggregate Score Calculation Loses Nuance

`_compute_final_score()` in report_serializer.py uses PASS=1, PARTIAL=0.5, FAIL=0 averaged, then maps to 1-5. This means 8 PASS + 2 PARTIAL = (8+1)/10 = 0.9 -> 4/5. But with Spec 004's per-criterion 1-5 scores, the aggregate should be the average of actual criterion scores.

## Fix

### Fix A: Enrich Executive Summary

In `_build_executive_summary()` in [justice.py:354-363](src/nodes/justice.py#L354-L363), include:

```python
def _build_executive_summary(criterion_results, repo_url=""):
    passed = sum(1 for c in criterion_results if c.verdict == VERDICT_PASS)
    partial = sum(1 for c in criterion_results if c.verdict == VERDICT_PARTIAL)
    failed = sum(1 for c in criterion_results if c.verdict == VERDICT_FAIL)
    total = len(criterion_results)
    
    # Key strengths (top PASS criteria)
    strengths = [c.dimension_name for c in criterion_results if c.verdict == VERDICT_PASS][:3]
    # Key gaps (FAIL/PARTIAL criteria)
    gaps = [c.dimension_name for c in criterion_results if c.verdict != VERDICT_PASS][:3]
    
    summary = f"Audit of {repo_url or 'target repository'}: {passed}/{total} criteria passed"
    if partial:
        summary += f", {partial} partial"
    if failed:
        summary += f", {failed} failed"
    summary += "."
    if strengths:
        summary += f" Key strengths: {', '.join(strengths)}."
    if gaps:
        summary += f" Areas needing improvement: {', '.join(gaps)}."
    summary += (
        " The Dialectical Bench (Prosecutor, Defense, Tech Lead) provided independent evaluations; "
        "the Chief Justice resolved conflicts using deterministic rules (security override, fact supremacy, functionality weight)."
    )
    return summary
```

### Fix B: Add repo_url and overall_score to AuditReport

Update `AuditReport` in [state.py](src/state.py):

```python
class AuditReport(BaseModel):
    repo_url: str = ""
    executive_summary: str
    overall_score: float = 0.0
    criterion_breakdown: list[CriterionResult]
    remediation_plan: str
```

Compute `overall_score` as the average of `final_score` values (now 1-5 per Spec 004) in `chief_justice()`.

### Fix C: Improve Remediation with Judge-Sourced Recommendations

In `_build_remediation_file_level()`, include the Tech Lead's argument as a recommendation source:

```python
def _build_remediation_file_level(criterion_id, verdict, summary, 
                                   evidence_locations=None, dimension_name="",
                                   dimension_description="", tech_lead_opinion=None):
    ...
    if tech_lead_opinion and tech_lead_opinion.argument:
        parts.append(f" **Tech Lead recommendation**: {tech_lead_opinion.argument[:300]}.")
    ...
```

### Fix D: Average Criterion Scores for Aggregate

```python
def _compute_final_score(criterion_breakdown):
    if not criterion_breakdown:
        return 0.0
    return sum(c.final_score for c in criterion_breakdown) / len(criterion_breakdown)
```

## Files to Change

- `src/state.py`: Add `repo_url` and `overall_score` fields to `AuditReport`.
- `src/nodes/justice.py`: Update `_build_executive_summary()`, `_build_remediation_file_level()`, and `chief_justice()`.
- `src/report_serializer.py`: Update `_compute_final_score()` to use criterion scores directly; display `repo_url` in report header.

## Testing

- Self-audit report should show repo URL in header.
- Executive summary should name specific strengths and gaps.
- Remediation entries should include Tech Lead recommendations.
- Aggregate score should reflect actual criterion scores (not just pass/fail counts).
