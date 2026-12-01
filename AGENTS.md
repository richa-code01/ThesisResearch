# AGENTS.md

Instructions for people and coding agents working in `rag-multiagent-cwe-vuln/`, plus the log of decisions that shape the evaluation. Read this before changing code, data or results.

## Overview

M.Tech thesis project of Richa Verma (25MCSS02), advised by Dr. Akshay Pandey, IIITDM Jabalpur.

Official title (do not rename): **RAG-Augmented Multi-Agent LLM Framework for Explainable Software Vulnerability Detection Using CWE Knowledge Bases.**

The system takes a Java unit and decides whether it is vulnerable, which CWE applies, which lines are responsible, the root cause and the fix. The answer is grounded in MITRE CWE text and checked by deterministic rules. The thesis claim is this specific composition plus an honest evaluation. It is not state of the art, not "the first RAG-CWE detector", and not a production SAST engine.

## Architecture

```text
Java unit (sanitised: no label hints)
  -> EvidenceAgent   regex rules mark suspicious spans (evidence only, never the decision)
  -> KnowledgeAgent  MiniLM + rule CWE ids + CWE relationships, fused with RRF, top 5
  -> ReasoningAgent  LLM via ChatProvider (Groq default), temperature 0, JSON schema output
  -> ValidatorAgent  schema, CWE exists in KB, cited lines exist, field consistency
  -> metrics against gold labels
```

A deterministic orchestrator (`src/cwe_vuln/orchestrator/pipeline.py`) runs the agents in this fixed order. It is not a chat between LLMs. Only the ReasoningAgent calls an LLM.

## Repository structure

| Path | Contents |
| --- | --- |
| `src/cwe_vuln/dataset/` | Unit loaders (seed, authored traps, Juliet, OWASP, Vul4J, CVEfixes), sanitizer, split builder `splits.py` |
| `src/cwe_vuln/knowledge/` | MITRE CWE XML parser and knowledge store |
| `src/cwe_vuln/retrieval/` | TF-IDF, MiniLM, hybrid RRF retriever |
| `src/cwe_vuln/sast/` | Regex evidence rules |
| `src/cwe_vuln/reasoner/`, `llm/` | LLM reasoner, prompts, template reasoner (ablation), provider layer |
| `src/cwe_vuln/validator/`, `orchestrator/` | Validator; pipeline wiring and logged confidence |
| `src/cwe_vuln/framework/` | `cwe-vuln-pipeline` and `cwe-vuln-eval` |
| `data/benchmarks/` | Vendored benchmark slices; `NOTICES.md` has sources, commits, licences |
| `data/splits/` | **Evaluation splits** (dev/test) and their audit report |
| `docs/dataset.md` | **Dataset used, reasons, split method, checks.** Source of truth for evaluation data. |
| `docs/design/`, `docs/thesis/` | HLD/LLD; thesis chapter notes |
| `results/` | Result JSON per trial. Earlier rows predate `docs/dataset.md` (see D-010). |
| `scripts/make_splits.py`, `scripts/check_splits.py` | Build and audit the splits |

## Things that are easy to get wrong

1. **Dev versus test.** Tune prompts, thresholds, top-k, few-shot examples and calibration on `data/splits/*_dev.json` only. Use `*_test.json` once per system to report results. The real-CVE set has no dev part on purpose.
2. **Juliet units are closures, not single methods.** In flow variants 21, 41, 42 and 45 the sink or source sits in helpers (`badSink`, `dataBad`). In 04 to 08 the branch condition sits in a field. The split files record the closure members and line ranges for each unit. `dataset/juliet.py` still extracts the entry method only and must be switched to the recorded closures before any run on the new split.
3. **Sanitize before any LLM sees code.** Juliet names, comments and file paths reveal the label (`bad()`, `/* FLAW */`, `CWE89_…`). `sanitize_unit` must be applied to every prompt. `scripts/check_splits.py` (J11) proves the sanitized units are clean.
4. **G2B safe units are constant-source code.** A model can pass them by spotting constants. Always report pair accuracy separately for G2B, B2G and plain pairs.
5. **Never mix tables.** Results on the seed, the authored traps, the old Juliet sample and the new split are different experiments. Do not put them in one table.
6. **Rate limits are results, not errors to hide.** If the free Groq tier stops a run, the row is `partial` or `skipped`. Never fill it in by hand or fall back silently to the template reasoner.
7. **Only the LLM is "the system".** The regex rules and the template reasoner are evidence and ablations, not the deployed default.

## Where to start

1. `docs/dataset.md`: what data is used and why.
2. `docs/architecture.md` and `docs/design/hld.md`: how the packages fit.
3. `src/cwe_vuln/orchestrator/pipeline.py`: the run order.
4. `rag-multiagent-context.txt`: project history. It still describes the earlier six-CWE scope; `docs/dataset.md` takes precedence for evaluation data.

## Commands

```bash
uv sync                                   # install (Python >= 3.11)
uv run pytest                             # tests; the LLM is mocked, no API key needed
uv run ruff check src tests scripts       # lint (config in pyproject.toml)
uv run cwe-vuln-pipeline --offline        # template ablation, no key needed
uv run cwe-vuln-pipeline                  # live LLM, needs a provider key in .env
uv run cwe-vuln-eval --suite <name>       # evaluation suites
uv run cwe-vuln-ui                        # local console on 127.0.0.1:8765

# Splits (see docs/dataset.md section 8)
uv run python scripts/make_splits.py  --juliet data/benchmarks/downloads/juliet-test-suite/src/testcases
uv run python scripts/check_splits.py --juliet data/benchmarks/downloads/juliet-test-suite/src/testcases \
    --nist-zip data/benchmarks/downloads/juliet-java-1.3.zip
```

## Environment setup

- Python 3.11+, [uv](https://docs.astral.sh/uv/).
- Live LLM: copy `.env.example` to `.env` and set `GROQ_API_KEY`, or choose another provider with `CWE_VULN_LLM_PROVIDER`, `CWE_VULN_LLM_MODEL` and `CWE_VULN_LLM_BASE_URL` (see `README.md`). `.env` is gitignored.
- MiniLM downloads on first use into `.cache/` (gitignored). If it fails, retrieval falls back to TF-IDF and records `embedder=tfidf_fallback`.
- Juliet source for the splits: clone the pinned mirror into `data/benchmarks/downloads/` (gitignored). The split files carry a SHA-256 per source file.

## Testing

- `uv run pytest` must pass before any commit (142 tests at the time of writing).
- Tests never call a live LLM and never require the MiniLM download.
- New dataset or split logic needs a unit test in `tests/dataset/`. Inline Java strings are enough; see `tests/dataset/test_splits.py`.
- After changing anything that affects the splits, run `scripts/check_splits.py`. Any FAIL blocks use of the split.

## Coding standards

- Follow the existing layered packages. A layer does not import from layers above it (dataset and knowledge know nothing about reasoner or orchestrator).
- Keep `splits.py` standard-library only, so the split can be rebuilt without the model stack.
- Deterministic by default: fixed seeds, sorted outputs, JSON written with sorted keys.
- Ruff rules from `pyproject.toml` (line length 100).

## Data and evaluation rules

- No invented numbers or citations. Every number in a doc or the thesis must come from a file in `results/` or `data/splits/`.
- Retracted rows stay retracted and archived, never deleted.
- Report confidence intervals (bootstrap) for headline metrics. Report per-CWE results but do not draw conclusions from small per-CWE differences.
- Keep partial and skipped runs labelled as such.
- Record model name, provider, date and token counts with every LLM result.

## Decisions log

Newest first. Each entry says what was decided, why, and where it is recorded. To change a decision, add a new entry rather than editing an old one.

| Id | Date | Decision | Reason | Recorded in |
| --- | --- | --- | --- | --- |
| D-012 | 2026-11-26 | The sanitizer maps every role identifier (`bad…`, `good…`, `…Bad…`, `…Good…`, `G2B`, `B2G`) to neutral `memberN` names and replaces CWE ids inside string literals. | The audit found label hints in 74 of 966 units (`dataBad`, `"CWE643_…Helper.xml"`). Vulnerable and safe units must use the same naming. | `src/cwe_vuln/dataset/sanitize.py`, check J11 |
| D-011 | 2026-11-26 | No unit in Juliet test may have the same normalised code as a unit in dev. Repeats inside a part are avoided. | G2B safe methods are identical across sources; 29 cross-split duplicates were found in the first draft. | `splits.py` `_sample_pairs`, check J10 |
| D-010 | 2026-11-26 | Earlier results (seed, authored traps, old Juliet sample C2, six-suite regex) are not compared with results on the new split. | Different data, entry-method units and the old sanitizer. | `docs/dataset.md` |
| D-009 | 2026-11-26 | Real-CVE set = CWE-Bench-Java (120) + Vul4J, keeping entries with a CVE id and a CWE id, deduplicated by CVE: 178 CVEs, test only. | Real code to test generalization; nothing tuned on it. | `data/splits/realcve_test.json` |
| D-008 | 2026-11-26 | OWASP Benchmark 1.2: stratified by category and label; 5+5 dev and 10+10 test per category (110 / 220). | Standard SAST benchmark with published scores; no grouping information exists. | `data/splits/owasp_*.json` |
| D-007 | 2026-11-26 | Juliet sample: 6 dev and 15 test pairs per CWE (138 / 345); pair = `bad()` closure + one safe closure from the same test case; G2B and B2G balanced where both exist. | Token budget (free tier 200k/day) against a ±5-point interval on the headline pair accuracy. | `data/splits/juliet_*.json` |
| D-006 | 2026-11-26 | Juliet split by source/sink combination; CWEs with fewer than 4 combinations split by flow variant. About 30% of each CWE's pool to dev. Seed 13. | Same source/sink = same bug; splitting by file would leak it across dev and test. | `splits.py`, check J6 |
| D-005 | 2026-11-26 | No train split. Dev for tuning, test for reporting only. | Nothing is trained; the LLM is used as is. | `docs/dataset.md` 4.1 |
| D-004 | 2026-11-26 | Juliet units are closures over same-file members; only the 22 single-file flow variants are eligible. Multi-file variants excluded. | 40% of selected vulnerable units need helpers; multi-file `a` files hide the sink. | `splits.py`, checks J3, J9, J12 |
| D-003 | 2026-11-26 | Juliet Java 1.3 from the `find-sec-bugs` mirror at `b2c6df37`. | Same mirror as earlier work; verified identical to the official NIST zip (check J0). | `data/splits/manifest.json` |
| D-002 | 2026-11-26 | 23 Juliet CWEs in 8 families (list in `docs/dataset.md` 3.1). CWE-476 and 690 dropped from the earlier 25-CWE draft. | Their Juliet tests have no attacker-controlled input, so they fail the D-001 rule. Juliet has no CWE-502. | `splits.py` `JULIET_CWES` |
| D-001 | 2026-11-26 | Scope is security weaknesses only. Code-quality, robustness (null, integer, array), malicious-code and deprecated CWEs are excluded. | Thesis topic; the knowledge layer explains attacker exploitation; comparable work does the same. | `docs/dataset.md` 1 |
| D-000 | before 2026-11 | Inherited: SAST is evidence, not the decision; the default path always calls the LLM; the validator is not tied to SAST agreement; confidence is logged, not a routing gate; invalid JSON retries once, then the template reasoner with `fallback_reason`; public-suite LLM rows from 2026-09-17 retracted. | Earlier phases. | `rag-multiagent-context.txt`, `README.md` |

## Boundaries

**Ask first:**

- Changing the CWE list, seed, split sizes, or any rule in `docs/dataset.md`.
- Running live LLM evaluations that spend the daily token budget.
- Changing the sanitizer, the validator rules, or the output schema (all affect comparability).
- Adding a dataset or a dependency.

**Never:**

- Tune on test data, or report a number that is not backed by a result file.
- Commit `.env`, API keys, `.cache/`, `data/benchmarks/downloads/` or zip files.
- Edit a past result file or fill in a partial row by hand.
- Generate exploit code. The prompts forbid it.
- Add employer-internal tool names, code or data to this public repository.
- Add UAV or compiler code here; that is the sibling project `LLM-Neural-Compiler/`.

## References

- `docs/dataset.md`: dataset, split, checks
- `data/benchmarks/NOTICES.md`: benchmark sources and licences
- `docs/architecture.md`, `docs/design/hld.md`, `docs/design/lld.md`
- `docs/advisor-phase-plan.md`: assignment sequence
- `rag-multiagent-context.txt`: project history
