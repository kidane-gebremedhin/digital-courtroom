# Implementation Plan: Fix Output Accuracy (Specs 001-008)

## Context

The Automaton Auditor produces inflated PARTIAL verdicts. Criteria that should score 4-5/5 receive 3/5 due to a cascade: (1) missing evidence from a NameError, (2) broken evidence-to-criterion matching makes `evidence_strong=False`, (3) unscoped `fact_supremacy` is a no-op, (4) dissent always fires and downgrades PASS→PARTIAL, (5) even surviving PASS caps at 4/5 due to fixed score mapping.

## Phase 1: Foundation Fixes (Specs 001, 002, 008)

### Step 1.1 — Fix NameError in detectives.py (Spec 001)
**File**: `src/nodes/detectives.py`
- **Line 208**: Insert `root = Path(repo_path)` before `judges_path = root / ...`

### Step 1.2 — Normalize evidence goal strings (Spec 002, part A)
**File**: `src/nodes/detectives.py`
- Line 99: `goal="graph orchestration"` → `goal="graph_orchestration"`
- Line 270: `goal="theoretical depth"` → `goal="theoretical_depth"`
- Line 288: `goal="report accuracy (paths)"` → `goal="report_accuracy"`
- Line 372: `goal="diagram architecture"` → `goal="swarm_visual"`

### Step 1.3 — Add canonical evidence-criterion mapping (Spec 002, part B)
**File**: `src/nodes/justice.py`
- Add `CRITERION_TO_EVIDENCE_GOALS` dict after line ~51 (after `SECURITY_VULNERABILITY_PHRASES`)
- Replace fuzzy matching in `_synthesize_criterion()` lines 294-308 with lookup against this mapping

### Step 1.4 — Remove cite validation fallback (Spec 008)
**File**: `src/nodes/judges.py`
- Line 201: `return valid if valid else list(cited[:3])` → `return valid`

---

## Phase 2: Scoped Fact Supremacy + Scoring Granularity (Specs 005, 004)

### Step 2.1 — Scope fact_supremacy to criterion (Spec 005)
**File**: `src/nodes/justice.py`
- Add `criterion_id: str` as first param to `fact_supremacy()` (line 82)
- Inside: filter evidence using `CRITERION_TO_EVIDENCE_GOALS` from Step 1.3
- Update call at line 284: pass `criterion_id`

### Step 2.2 — Weighted-average-based 1-5 scoring (Spec 004)
**File**: `src/nodes/justice.py`
- Add `_compute_final_score_1_5(verdict, weighted_score_0_10) -> int` function
  - PASS: max(3, raw) → range 3-5
  - PARTIAL: max(2, min(4, raw)) → range 2-4  
  - FAIL: min(2, raw) → range 1-2
- Update `_synthesize_criterion()` line 336: replace `VERDICT_SCORE_0_10.get(verdict)` with `_compute_final_score_1_5(verdict, weighted)`
- Update security_override branch (line 278): use `_compute_final_score_1_5(sec, 2.0)`
- Remove `VERDICT_SCORE_0_10` constant

**File**: `src/report_serializer.py`
- Lines 89-91: Since `c.final_score` is now 1-5, use `int(c.final_score)` directly instead of `_score_1_to_5(c.final_score)`
- Keep `_score_1_to_5()` for judge opinion display (line 102, `op.score` is still 0-10)
- Update `_compute_final_score()` lines 16-28: average `c.final_score` values (now 1-5) instead of PASS/PARTIAL/FAIL counting

**ATOMICITY**: justice.py, report_serializer.py changes must be done together. If justice.py writes 1-5 but serializer still calls `_score_1_to_5()` on it, score 4 → `round(4/10*5)` = 2. Severe regression.

---

## Phase 3: Dissent Calibration + Judge Context (Specs 007, 003)

### Step 3.1 — Raise variance threshold + margin-aware dissent (Spec 007)
**File**: `src/nodes/justice.py`
- Line 34: `VARIANCE_HIGH_THRESHOLD = 3` → `VARIANCE_HIGH_THRESHOLD = 4`
- Lines 147-150 in `variance_re_evaluation()`: Add margin check — if weighted_score exceeds pass_thresh by >=1.5, return PASS even without evidence_strong

**File**: `src/nodes/judges.py`
- Lines 44-45 in `PROSECUTOR_SYSTEM`: Replace `"Give low scores (0-4) when evidence is absent, weak, or contradicts"` with differentiated ranges:
  - 0-2: absent/contradicts
  - 3-5: partial with clear gaps
  - 6-8: comprehensive with minor issues
  - 9-10: flawless

**File**: `rubric/week2_rubric.json`
- Line ~99: `"variance_threshold": 3` → `"variance_threshold": 4`

### Step 3.2 — Full criterion context for judges (Spec 003)
**File**: `src/nodes/context.py`
- Lines 77-84: Expand `rubric_dimensions` to include `forensic_instruction`, `success_pattern`, `failure_pattern` from the rubric JSON (currently only passes `id`, `name`, `description`)

**File**: `src/nodes/judges.py`
- `_run_judge()` lines 233-237: When `criterion_id` is set, build `rubric_summary` from the specific dimension's `success_pattern`/`failure_pattern`/`forensic_instruction` instead of `str(rubric_dimensions)[:600]`
- `_evidence_for_prompt()` line 95: Increase content limit from 1200 to 2500 chars

---

## Phase 4: Report Quality (Spec 006)

### Step 4.1 — Add repo_url and overall_score to AuditReport
**File**: `src/state.py`
- Add `repo_url: str = ""` and `overall_score: float = 0.0` to `AuditReport` (defaults keep backward compat)

### Step 4.2 — Enrich executive summary and compute overall_score
**File**: `src/nodes/justice.py`
- `_build_executive_summary()`: Accept `repo_url`, name top strengths and gaps
- `chief_justice()`: Compute `overall_score` as average of `c.final_score` values; pass `repo_url` from state

### Step 4.3 — Display repo_url and use criterion-based aggregate
**File**: `src/report_serializer.py`
- Add repo_url display after `# Audit Report` header
- Use `report.overall_score` when available instead of recomputing

---

## Verification

1. **After Phase 1**: Run `uv run python -m auditor --repo <self-url> --pdf <report-path> --self-audit`
   - Check evidences["repo"] contains `goal="judicial_nuance"` with `found=True`
   - Check evidence goals use underscore format
   - Check no hallucinated citation refs in output

2. **After Phase 2**: Run self-audit again
   - Confirm criteria with strong evidence can score 5/5
   - Confirm `swarm_visual` with no images gets FAIL from fact_supremacy
   - Compare before/after PARTIAL count

3. **After Phase 3**: Run self-audit twice (LLM variance check)
   - Prosecutor scores should be more differentiated (not always 2-4)
   - Judge arguments should reference specific success/failure patterns
   - PARTIAL count should decrease further

4. **After Phase 4**: Inspect generated report
   - Report header shows repo URL
   - Executive summary names strengths and gaps
   - Aggregate score reflects actual criterion scores

5. **Regression**: Run against a known-weak repo to confirm FAIL verdicts still fire

## Files Modified (summary)

| File | Phases |
|------|--------|
| `src/nodes/detectives.py` | 1 |
| `src/nodes/justice.py` | 1, 2, 3, 4 |
| `src/nodes/judges.py` | 1, 3 |
| `src/report_serializer.py` | 2, 4 |
| `src/state.py` | 4 |
| `src/nodes/context.py` | 3 |
| `rubric/week2_rubric.json` | 3 |
