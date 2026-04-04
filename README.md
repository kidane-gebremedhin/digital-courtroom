# Automaton Auditor

A production-grade multi-agent AI audit system that evaluates code repositories against a structured rubric. Built with **LangGraph**, it uses a "Digital Courtroom" architecture where parallel detective agents collect forensic evidence, three judge personas evaluate that evidence through conflicting lenses, and a deterministic Chief Justice synthesizes final verdicts.

## Architecture

```
START
  |
  v
[ContextBuilder] ── load rubric, route instructions
  |
  v
[FAN-OUT #1: Detectives] ── parallel evidence collection
  |-- RepoInvestigator  (clone repo, AST analysis, git history)
  |-- DocAnalyst        (PDF text extraction, claim validation)
  +-- VisionInspector   (diagram classification, optional)
  |
  v
[EvidenceAggregator] ── merge all evidence
  |
  v
[FAN-OUT #2: Judges] ── parallel evaluation
  |-- Prosecutor  (strict, adversarial lens)
  |-- Defense     (charitable advocate lens)
  +-- Tech Lead   (pragmatic engineering lens)
  |
  v
[JudgesAggregator] ── collect all opinions
  |
  v
[Chief Justice] ── deterministic synthesis rules
  |
  v
[ReportWriter] ── markdown report generation
  |
  v
END
```

### Key Design Decisions

- **Two fan-out/fan-in patterns**: Detectives collect evidence in parallel from independent sources; judges evaluate identical evidence through conflicting perspectives to capture nuance and disagreement.
- **AST-based code analysis**: Uses Python's `ast` module (not regex) for reliable detection of StateGraph definitions, edges, fan-out/fan-in structure.
- **Deterministic synthesis**: The Chief Justice applies hardcoded Python rules (not LLM calls) including security override (caps score at 3), fact supremacy (detective facts override judge opinions), and weighted scoring (TechLead 1.5x, Prosecutor 1.2x, Defense 0.9x).
- **Sandboxed repo cloning**: Repos are cloned into temporary directories using `subprocess.run()` with list args (no shell injection).
- **Structured outputs**: All agents produce Pydantic-validated models (`Evidence`, `JudicialOpinion`, `CriterionResult`) ensuring type safety throughout the pipeline.

## Setup

### Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager
- An API key for at least one supported LLM provider

### Installation

```bash
# 1. Install uv (if needed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Clone the repository
git clone https://github.com/your-username/automaton-auditor.git
cd automaton-auditor

# 3. Create and sync the environment
uv sync

# 4. Configure environment
cp .env.example .env
# Edit .env and set your API key (see Configuration below)
```

## Configuration

### LLM Provider (required)

Set `LLM_PROVIDER` in `.env` to one of the supported providers:

| Provider | Env Var | Model |
|----------|---------|-------|
| OpenRouter (default) | `OPENROUTER_API_KEY` | google/gemini-2.5-flash-preview |
| OpenAI | `OPENAI_API_KEY` | gpt-4o |
| Google Gemini | `GOOGLE_API_KEY` | gemini-2.0-flash |
| DeepSeek | `DEEPSEEK_API_KEY` | deepseek-chat |

```bash
# Example: using OpenRouter (default)
LLM_PROVIDER=openrouter
OPENROUTER_API_KEY=sk-or-...
```

### PDF Processing (optional)

| Variable | Effect |
|----------|--------|
| `AUDITOR_FULL_PDF=1` | Use Docling for PDF conversion (OCR, layout, page images). Can be slow on CPU. |
| `AUDITOR_SKIP_VISION=1` | Skip the VisionInspector node entirely. |

By default, PDF text is extracted with **pypdf** (lightweight, no OCR).

### LangSmith Tracing (optional)

```bash
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=<your-key>   # from https://smith.langchain.com
LANGCHAIN_PROJECT=automaton-auditor
```

## Usage

### Run an Audit

```bash
# Audit a repo with an accompanying PDF report
uv run python -m auditor --repo https://github.com/user/repo --pdf path/to/report.pdf

# Repo-only audit
uv run python -m auditor --repo https://github.com/user/repo

# PDF-only audit
uv run python -m auditor --pdf path/to/report.pdf
```

### Self-Audit Mode

Self-audit mode saves the generated report to `audit/report_onself_generated/` instead of the default peer report directory:

```bash
uv run python -m auditor --repo <url> --pdf <path> --self-audit
```

### Output

The CLI runs the full pipeline (Detectives -> EvidenceAggregator -> Judges -> Chief Justice -> Report) and produces a Markdown audit report containing:

- **Executive Summary** with overall score
- **Criterion-by-Criterion Breakdown** with scores, arguments, cited evidence, and dissent notes
- **Remediation Plan** with prioritized action items

Reports are saved to:
- `audit/report_onpeer_generated/` (default)
- `audit/report_onself_generated/` (with `--self-audit`)

## Project Structure

```
automaton-auditor/
├── auditor/
│   └── __main__.py              # CLI entrypoint
├── src/
│   ├── config.py                # .env loading, LLM factory, tracing setup
│   ├── graph.py                 # StateGraph definition and routers
│   ├── state.py                 # AgentState, Evidence, JudicialOpinion, CriterionResult
│   ├── report_serializer.py     # Markdown report generation
│   ├── nodes/
│   │   ├── context.py           # Rubric loading and targeting protocol
│   │   ├── detectives.py        # RepoInvestigator, DocAnalyst, VisionInspector
│   │   ├── judges.py            # Prosecutor, Defense, TechLead judge nodes
│   │   └── justice.py           # Chief Justice synthesis and report writing
│   └── tools/
│       ├── repo_tools.py        # Sandboxed git clone, AST analysis, git history
│       ├── doc_tools.py         # PDF extraction (pypdf/Docling)
│       └── vision_tools.py      # Diagram analysis
├── rubric/
│   └── week2_rubric.json        # Audit rubric with 9 dimensions and synthesis rules
├── audit/
│   ├── report_onself_generated/ # Self-audit reports
│   └── report_onpeer_generated/ # Peer audit reports
├── docs/
│   └── ARCHITECTURE.md          # Detailed architectural documentation
├── pyproject.toml               # Dependencies and project metadata
├── .env.example                 # Environment variable template
└── uv.lock                      # Locked dependency versions
```

## Rubric Dimensions

The audit evaluates repositories across 9 dimensions:

| Dimension | Source | What It Checks |
|-----------|--------|----------------|
| Git Forensic Analysis | Repo | Commit count, progression patterns (setup -> tools -> graph) |
| State Management Rigor | Repo | Pydantic models, Annotated reducers, Evidence/JudicialOpinion types |
| Graph Orchestration | Repo | Two fan-out/fan-in patterns, StateGraph, conditional edges |
| Safe Tool Engineering | Repo | Sandboxed clone, subprocess (not os.system), error handling |
| Structured Output Enforcement | Repo | `.with_structured_output()`, retries on parse failure |
| Judicial Nuance & Dialectics | Repo | Three judge personas with <50% prompt overlap, conflicting scores |
| Chief Justice Synthesis | Repo | Hardcoded rules (security override, fact supremacy, weighted scoring) |
| Theoretical Depth | PDF | Discussion of Dialectical Synthesis, Fan-In/Fan-Out, Metacognition |
| Report Accuracy | PDF | File paths mentioned in report actually exist in repo |

## Dependencies

Core dependencies managed by [uv](https://docs.astral.sh/uv/):

- **langgraph** -- StateGraph orchestration with fan-out/fan-in
- **langchain** / **langchain-openai** / **langchain-google-genai** -- LLM integration
- **pydantic** -- Structured output validation
- **pypdf** -- Lightweight PDF text extraction
- **docling** -- Advanced PDF conversion with OCR (optional)
- **python-dotenv** -- Environment variable management

## License

See [LICENSE](LICENSE) for details.
