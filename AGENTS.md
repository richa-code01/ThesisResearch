# AGENTS.md — complete project context

**Read this whole file before doing anything in this repository.** It is written so that an agent with no other context can understand the project, reproduce every reported number, edit the seminar deck safely, and continue the work. It supersedes `docs/DESIGN_LOCKED.md` and `.kiro/steering/project_context.md`, which describe the 2026-12-01 pipeline (regex rules, "V9", F1 0.713). Everything in those two files that is not repeated elsewhere here is in §19, so this file alone is enough; the two are kept only as history.

Last full update: 2026-12-17. Repository root: `/Users/richavrm/Downloads/rag_research/` (public mirror: `github.com/richa-code01/rag-multiagent-cwe-vuln`).

---

## Contents

1. Project identity
2. Status at a glance
3. The final pipeline, in full detail
4. Datasets, splits and leakage rules
5. The knowledge base and the code index
6. Environment setup from scratch
7. Reproducing every final number
8. Final results and how to read them
9. Metric definitions (with formulas)
10. How we got here: the experiment history
11. Ideas tried and rejected (do not re-propose without new evidence)
12. Prior work and how we compare
13. The seminar deck: how it is built and how to edit it
14. Open work and next steps
15. Rules for agents
16. Repository map
17. Decision log
18. Glossary
19. Appendix: earlier context carried over (stratified ladder, scripts, scorecard, fast-path detail, future-work costs, timeline, model rationale, working with the user)

---

## 1. Project identity

- **Student:** Richa Verma (25MCSS02), M.Tech CSE, PDPM IIITDM Jabalpur. **Advisor:** Dr. Akshay Pandey (Assistant Professor).
- **Official thesis title (do not rename):** *RAG-Augmented Multi-Agent LLM Framework for Explainable Software Vulnerability Detection Using CWE Knowledge Bases.*
- **What the system does:** takes one Java method (a "unit"), decides **vulnerable or safe**, names the **CWE** (MITRE weakness type, e.g. CWE-89 SQL injection), and returns the evidence behind the verdict: the static-analysis rule that fired, the MITRE entries used, and the LLM's reason.
- **What the thesis claims:** a specific composition (Semgrep evidence + retrieval over MITRE's CWE catalog with its hierarchy + code-to-code retrieval + a local 8B LLM with a critic + a rule-based fast path) and an **honest evaluation** on three Java benchmarks. It does **not** claim state of the art, "the first RAG-CWE detector", or a production SAST tool.
- **The user:** writes code daily but is new to research. Explain new concepts in plain words with a worked example from this repo, tie claims to a file, and prefer tables. She often edits the deck by hand in PowerPoint (see §13).

---

## 2. Status at a glance

| Item | State |
|---|---|
| Final design | Fixed 2026-12-04 **before** the final test runs (§3) |
| Final test runs | Done 2026-12-04: Juliet test 690, OWASP test 220, JavaVulBench 324, plus a 258-unit Juliet held-out check. Results: `results/thesis/final_20261204/SUMMARY.md` |
| Headline (final design) | Juliet F1 0.698, MCC 0.26 (Semgrep alone 0.476 / 0.21). OWASP F1 0.695, MCC 0.24 (Semgrep alone 0.745 / 0.43). JavaVulBench F1 0.526, MCC −0.07 (Semgrep 0.036 / 0.06) |
| Seminar deck | 27 slides, `docs/Richa_Verma_Progress_Seminar.pptx`, last commit `a010814`. The `.pptx` is the source of truth; the generator script is out of date (§13) |
| Open items | Seminar date on slide 1; slide 8 seeds wording; critic improvement; real-CVE limitation (§14) |
| Tests | `uv run pytest -q` → 166 tests, all pass |

---

## 3. The final pipeline, in full detail

### 3.1 Diagram

```
Java method under test (sanitised: role names, comments, CWE strings removed)
   │
   ▼
Agent 1  EvidenceAgent      Semgrep 1.187.0, community packs p/java + p/security-audit (pinned)
   │                        output: findings, each with rule_id, CWE ids, line span
   ▼
Agent 2  KnowledgeAgent     4 ranked lists of CWE ids, merged with Reciprocal Rank Fusion (k = 60):
   │                          (a) MiniLM text match: code window vs MITRE CWE descriptions
   │                          (b) UniXcoder code match: code window vs 197 labelled vulnerable Java methods
   │                          (c) Semgrep's CWE ids (every finding, trusted or not)
   │                          (d) 1-hop MITRE graph neighbours (parent / child / peer) of the top hits
   │                        output: top-5 CWEs → their MITRE text; Java examples for the top 3;
   │                                one Juliet-dev vulnerable/fixed pair for the best-ranked CWE that has one
   ▼
   Did Semgrep report any finding?
   ├── No  → NORMAL PATH (2 LLM calls)
   │         Agent 3 ReasoningAgent  Llama 3.1 8B: verdict + CWE + reason from the prompt above
   │         Agent 4 ValidatorAgent  Llama 3.1 8B critic: confirms or overturns a "vulnerable" verdict
   │
   └── Yes → FAST PATH (1 LLM call)
             Agent 4 ValidatorAgent  checks Semgrep's finding and picks the exact CWE from the top 5;
                                     Agent 3 is skipped
   ▼
Veto: a "vulnerable" verdict whose CWE is in a veto family (weak crypto/hash, CWE-319, CWE-90,
      insecure cookie) is dropped when Semgrep found nothing in that family
   ▼
Output: verdict, CWE, reason, Semgrep finding, MITRE entries used
```

### 3.2 Exact configuration of the final run

`results/thesis/final_20261204/final_flags.txt`:

```
--retrieval v10 --critic legacy --evidence semgrep --decision fastall+veto
```

| Flag | Meaning |
|---|---|
| `--retrieval v10` | Query window centred on the first dangerous call (`sink_window` in `scripts/v10_common.py`), plus the UniXcoder code index as an extra RRF list |
| `--critic legacy` | The calibrated V9 critic prompt (`CRITIC_SYSTEM_PROMPT`, `scripts/run_v8_semantic_validator.py`), which keeps "vulnerable" when unsure |
| `--evidence semgrep` | Semgrep findings, not the old 6 regex rules, feed retrieval |
| `--decision fastall+veto` | Any Semgrep finding → fast path; veto on. Other decision layers (`none`, `fast+veto` = only 4 trusted rules routed, …) are stored per unit for comparison |

Runner: `scripts/run_v10_pipeline.py`. Shared logic: `scripts/v10_common.py`. Semgrep wrapper: `src/cwe_vuln/sast/semgrep.py`. Code index: `src/cwe_vuln/retrieval/code_index.py`.

### 3.3 Each agent

**Agent 1, EvidenceAgent (Semgrep).**
- Semgrep is a rule-based static analyzer (SAST: Static Application Security Testing). People write code patterns, and Semgrep matches them against the code's syntax tree, with some data-flow tracking inside a file. No machine learning is involved.
- Packs `p/java` and `p/security-audit` are downloaded once into git-ignored `.cache/semgrep-rules/` and their sha256 is recorded with the findings: p/java `7d0e2b65…ab8e0e`, p/security-audit `6d2f9a77…ee1313`.
- **Licence:** Semgrep Rules License v1.0 allows use but not redistribution, so never commit the rule files.
- Findings are computed once per split by `scripts/build_semgrep_evidence.py` into `results/thesis/semgrep_evidence/<dataset>_<split>.json`. Runs read these files; they never call Semgrep themselves.
- Juliet findings are mapped to a unit by line range. An OWASP file is one unit. A JavaVulBench method is wrapped in its package and class and written to `.cache/javavulbench_units/`.

**Agent 2, KnowledgeAgent (retrieval).**
- **Text list:** `all-MiniLM-L6-v2` embeddings of each CWE entry's text, cosine similarity to the query window.
- **Code list:** `microsoft/unixcoder-base` (125M parameters, encoder-only mode, mean-pooled, L2-normalised, 512 tokens) over 197 labelled vulnerable methods: 59 MITRE "Bad" examples and 138 Juliet dev vulnerable methods, covering 46 CWEs. A CWE's code score is its **best** matching example (max, not mean).
- **Leakage guards on the code list:** a unit's own pair is skipped; for template-split CWEs, examples sharing the unit's (CWE, combo) are skipped; any example with cosine ≥ 0.99 is skipped.
- **Semgrep list:** the CWE ids of all findings, in order. CWE-326 is reported as CWE-327.
- **Graph list:** MITRE parent/child/peer neighbours of the top hits.
- **RRF:** each list gives a CWE `1 / (60 + rank)` and the points are added (formula in §9). The top 5 go to the prompt.
- The code-index examples **only rank** CWEs; they are **not pasted** into the prompt. The prompt gets: MITRE text for the top 5, MITRE Java examples for the top 3, and one Juliet-dev vulnerable/fixed pair for the highest-ranked CWE that has one. Dev runs skip the unit's own pair and same-template pairs.

**Agent 3, ReasoningAgent.**
- Llama 3.1 8B, Q4_K_M, about 4.9 GB, served locally by Ollama, temperature 0, JSON output.
- System prompt `SYSTEM_PROMPT` is in `scripts/run_v4_rag_with_code.py`. Output: `{decision, cwe_id, confidence, reason}`.
- Ollama's context window was checked at 32,768 tokens, so long prompts are not cut.

**Agent 4, ValidatorAgent (critic).**
- Same model.
- **Normal path:** `CRITIC_SYSTEM_PROMPT` (`scripts/run_v8_semantic_validator.py`) asks whether the cited CWE fits the code and says "when in doubt, prefer true". It only reviews "vulnerable" verdicts and can only remove alarms, never add one.
- **Fast path:** `ROUTED_CRITIC_SYSTEM_PROMPT` (`scripts/run_rule_routed_pipeline.py`) checks Semgrep's finding and picks the CWE from the candidates.
- **Known weakness:** in the final test runs it overturned **none** of the 334 Semgrep findings it checked (189 on Juliet + 145 on OWASP). On the fast path, Semgrep's answer is effectively final.

**Veto.**
- **What it does:** removes LLM alarms in families where Semgrep's recall is near-perfect. If Semgrep, which catches almost all of these bugs, saw nothing, the alarm is probably false.
- **Families:** weak crypto/hash (326, 327, 328, 916, 759, 760), CWE-319, CWE-90 and insecure cookie (614, 1004, 315).
- **How they were chosen:** on dev only, by `scripts/pick_semgrep_trust.py` (Semgrep flags ≥ 90 % of the family's vulnerable dev units, over ≥ 5 units). Result: `results/thesis/semgrep_evidence/trust_dev.json`.
- **Effect on test:** it dropped 14 Juliet, 16 OWASP and 7 JavaVulBench alarms.

### 3.4 Cost and speed

- **LLM calls:** at most 2 per unit, and 1 on the fast path. The fast path covered 27 % of Juliet units and 66 % of OWASP.
- **Median time per unit:** 5.1 s on Juliet, 3.7 s on OWASP.
- **Money:** $0, because everything runs locally and code never leaves the machine.

---

## 4. Datasets, splits and leakage rules

### 4.1 Juliet (NIST Juliet Test Suite for Java v1.3, synthetic)

- **Source:** the `find-sec-bugs` mirror at commit `b2c6df3733e2176fe7097e4784895c6891632b4c`, verified identical to the official NIST zip. Clone it into `data/benchmarks/downloads/juliet-test-suite/` (git-ignored).
- **Scope:** **23 CWEs in 8 families**. Each unit is a method *closure*, meaning the entry method plus its same-file helpers at recorded line ranges, wrapped in a class.
- **Splits** (built by `scripts/make_splits.py`, audited by `scripts/check_splits.py`, seed 13):

| Split | File | Size | Use |
|---|---|---|---|
| test | `data/splits/juliet_test.json` | 345 pairs = 690 units (15 pairs, 30 units per CWE) | Final numbers only. Each variant runs once |
| dev | `data/splits/juliet_dev.json` | 138 pairs = 276 units (6 pairs per CWE) | All design decisions; source of the few-shot pairs and of the 138 code-index methods |
| dev_strat46 | `data/splits/juliet_dev_strat46.json` | 46 pairs (2 per CWE) | Quick iteration subset of dev |
| holdout | `data/splits/juliet_holdout.json` | 129 pairs = 258 units, from dev-side cases unused by dev, no shared code with dev or test | Validates dev-tuned rules (used for the twin-margin decision); never test |

- **Split method:** for most CWEs, by source/sink **combination**, so the same bug template never appears in both dev and test. CWEs with fewer than 4 combinations are split by flow variant. No normalised code is shared between dev and test (check J10).
- **Label leaks** (`bad()`, `goodG2B`, `/* FLAW */`, `CWE89_…` names) are removed by `sanitize_unit` (`src/cwe_vuln/dataset/sanitize.py`) before any model sees the code (check J11).
- **Safe-unit types:** G2B safe methods replace the attacker source with a constant, B2G safe methods sanitise before the sink, and plain safe methods use a safe API. Report them separately when analysing false alarms.

### 4.2 OWASP Benchmark for Java v1.2 (synthetic web servlets)

- **Contents:** 2,740 cases in 11 categories: SQL (89), command (78), LDAP (90), XPath (643), XSS (79), path traversal (22), trust boundary (501), weak encryption (327), weak hash (328), weak random (330) and cookie Secure flag (614). Cases are not paired.
- **Splits:**

| Split | File | Size | Use |
|---|---|---|---|
| test220 | `data/splits/owasp_test.json` | 220 = 10 vulnerable + 10 safe per category | **The final reported OWASP numbers** |
| test (extended) | `data/splits/owasp_test_extended.json` | 919, a superset of the 220 | Used in the 2026-12-03 V10 run only; not rerun with the final design |
| dev | `data/splits/owasp_dev.json` | 110 = 5 + 5 per category | Design decisions only |

- **Why OWASP is harder:** safe cases still read user input and call the dangerous function. They are safe only because of a branch that never runs or a value that is replaced.
- **Label hints are scrubbed:** every file names its category (`"/sqli-00/BenchmarkTest00012"`, "Problem executing cmdi"). `scrub_benchmark_names` (`src/cwe_vuln/dataset/owasp.py`) removes these; no hints remain in any of the 2,740 files.
- **OWASP data never becomes examples:** OWASP dev cases are never put in the code index or used as few-shot examples. The benchmark is templated, and 821 of 919 test cases have a dev case at cosine ≥ 0.9.
- **Scoring:** OWASP labels parent CWEs (22, 79, 330) where the pipeline may name a child. "Exact or child" counts a child of the gold CWE as correct; the strict number is reported too.

### 4.3 JavaVulBench (real CVEs; limitation only)

- **Source:** Szolnoki & Antal, ASE 2026, arXiv 2607.02825, [Zenodo record 21353371](https://zenodo.org/records/21353371). Data CC-BY-4.0, code MIT.
- **Download:** `javavulbench-core.zip` (513 MB, sha256 `e86d47420553496c7c3b086873116b4b76ec57428dab8bf6b8a89a7f7ff75a94`) goes into `.cache/downloads/`. Unzip its `javavulbench/data/*` folders into `data/benchmarks/downloads/jvb/` (git-ignored).
  - **Never put the zip under `data/benchmarks/`:** a test rejects files over 95 MB there.
- **Our split** (`scripts/make_javavulbench_split.py` → `data/splits/javavulbench_test.json`): 162 vulnerable/patched pairs = 324 methods in our evaluated CWEs, from 103 CVEs in 85 projects.
  - **Filters:** a single CWE tag; the twins differ after whitespace is removed; diff-fallback fragments (class `<from_diff>`) are dropped.
  - **Post-cutoff subset:** 54 pairs published after Llama 3.1's training cutoff (from 2024-01-01) are reported separately.
- **Test only:** nothing is tuned on it.
- **Semgrep barely fires here:** it flags only 4 of 324 methods, because real-CVE methods receive tainted data as a parameter. So nearly every unit takes the normal path.

### 4.4 Things defined but not used for final numbers

`data/splits/realcve_test.json` (178 CVEs from CWE-Bench-Java and Vul4J, stored as commit ids) needs a fetcher that was never built. JavaVulBench replaced it.

### 4.5 Leakage rules (never break these)

1. Tune only on dev (Juliet dev, OWASP dev) or the Juliet held-out slice. Run test once per variant.
2. Test units are never in the code index, the few-shot pool or the safe-twin index.
3. OWASP dev never becomes reference material (templated near-copies).
4. Sanitise every unit before it reaches a model or the code index.
5. Any rule decided after seeing a test result must be disclosed. This applies to Semgrep as agent 1, which was added after the first OWASP test run (§10).

---

## 5. The knowledge base and the code index

### 5.1 MITRE CWE knowledge base (`data/cwe/knowledge.json`, committed)

- **Source:** MITRE CWE catalog **v5.0** (28 Oct 2026), stored at `data/benchmarks/downloads/cwec_v5.0.xml`. The catalog lists 956 weaknesses.
- **Builder:** `src/cwe_vuln/knowledge/cwe_xml.py` (run `uv run python -m cwe_vuln.knowledge.cwe_xml`). Rebuilding is not needed, since the JSON is committed.
- **Seeds** (`SEED_IDS`):
  - The 23 Juliet CWEs.
  - 4 broader parents they map to: 79, 22, 798 and 502.
  - 3 CWEs from real-Java-CVE data: 94, 20 and 835. Four more listed (19, 254, 264, 310) are old NVD categories, not MITRE weaknesses, so they are skipped.
  - 2 OWASP-only CWEs: 614 and 501.
- **1-hop expansion:** every CWE directly linked to a seed in MITRE's Research view (CWE-1000), as parent, child or peer. The Juliet-era KB had 30 seeds + 27 neighbours = 57 entries. Adding 614, 501 and its peer 349 gives **60 entries** in the final pipeline.
  - **Why only 1 hop:** a second hop adds only 7 entries, mostly very broad classes such as CWE-691.
- **Each entry holds:** id, name, description, consequences, mitigations, parent/child/peer relationships and MITRE's code examples.
  - **Java examples:** 66 in total, **59 "Bad" (vulnerable) and 7 "Good" (safe)**.
  - Do not claim the LLM sees a safe version for every CWE: only 7 safe examples exist.

### 5.2 Code index (UniXcoder) and safe-twin index

- **Code index:** 197 vulnerable examples (59 MITRE Bad + 138 Juliet dev vulnerable methods, stored as their sink-centred window), covering 46 CWEs. Built by `build_code_index` in `scripts/v10_common.py`.
- **Safe-twin index:** 145 safe examples (7 MITRE Good + 138 Juliet dev fixed methods), built by `build_safe_index`. It is used only for the twin-margin experiment (§10.6). The final decision does not use it.

### 5.3 Where each label comes from (a common question)

Nothing is inferred; the labels come with the data.

| Item | Where its label comes from |
|---|---|
| MITRE prose | It *is* the CWE's own entry |
| MITRE Java examples | Marked "Bad" or "Good" by MITRE |
| Juliet dev methods | `bad()` vs `good…()` methods, in files named by CWE |

Search only decides which CWEs and examples are relevant. The LLM makes the vulnerable/safe decision.

---

## 6. Environment setup from scratch

The machine used: macOS, Apple M4 Pro, 37 GB unified memory.

```bash
# 1. Python env (Python >= 3.11, uv)
cd /Users/richavrm/Downloads/rag_research
uv sync
uv pip install semgrep            # Semgrep 1.187.0 was used; it is not in pyproject.toml

# 2. LLM: Ollama with Llama 3.1 8B (Q4_K_M)
ollama pull llama3.1
ollama serve                       # keep this running in its own terminal tab
# .env (gitignored):  CWE_VULN_LLM_PROVIDER=ollama   CWE_VULN_LLM_MODEL=llama3.1

# 3. UniXcoder must be in the local HF cache (the code loads it with local_files_only=True)
uv run python -c "from transformers import AutoModel, AutoTokenizer as T; \
  c='.cache/huggingface'; T.from_pretrained('microsoft/unixcoder-base', cache_dir=c); \
  AutoModel.from_pretrained('microsoft/unixcoder-base', cache_dir=c)"
# MiniLM (all-MiniLM-L6-v2) downloads into .cache/ on first use.

# 4. Juliet source (pinned)
git clone --filter=blob:none --no-checkout https://github.com/find-sec-bugs/juliet-test-suite.git \
    data/benchmarks/downloads/juliet-test-suite
git -C data/benchmarks/downloads/juliet-test-suite checkout b2c6df3733e2176fe7097e4784895c6891632b4c

# 5. OWASP Benchmark 1.2 is vendored under data/benchmarks/owasp-benchmark/ (committed).

# 6. JavaVulBench (see §4.3): zip to .cache/downloads/, verify sha256, unzip data/ into
#    data/benchmarks/downloads/jvb/

# 7. Check everything
uv run pytest -q                   # 166 tests; no live LLM or model download needed
uv run ruff check src tests scripts
```

**Runtime constraint, important for agents.** A process an agent starts from its own shell (`nohup`, `&`, `setsid`) dies when the agent's runtime is recycled. For anything longer than about 30 minutes, give the user the command to run in their own macOS Terminal, prefixed with `caffeinate -i`, laptop plugged in, lid open. Ollama serves one request at a time, so do not start agent-side LLM runs while the user's chain is running.

---

## 7. Reproducing every final number

**Order and timings (user terminal):**

```bash
cd /Users/richavrm/Downloads/rag_research
mkdir -p results/thesis/final_20261204

# (a) Semgrep evidence for every split (seconds; already committed)
uv run python scripts/build_semgrep_evidence.py

# (b) Trust and veto rules from dev (seconds; already committed as trust_dev.json)
uv run python scripts/pick_semgrep_trust.py

# (c) Final chain: held-out Juliet (~35 min) -> margin pick -> Juliet test (~80 min)
#     -> JavaVulBench (~40 min) -> OWASP 919 (~2.3 h) -> dev runs (~1 h, reporting only)
caffeinate -i ./scripts/run_final.sh 2>&1 | tee -a results/thesis/final_20261204/chain.log
#     In the reported run, the chain was stopped (Ctrl-C) when [test_owasp] started,
#     and OWASP was run on the original 220 instead (~35 min):
caffeinate -i uv run python scripts/run_v10_pipeline.py --dataset owasp --split test220 \
    $(cat results/thesis/final_20261204/final_flags.txt) \
    --output results/thesis/final_20261204/test220_owasp.json

# (d) Summary tables (seconds)
uv run python scripts/summarise_final.py results/thesis/final_20261204 \
    > results/thesis/final_20261204/SUMMARY.md
```

- Runs checkpoint every 20 units to `<output>.partial.json`. Rerunning the same command resumes; finished steps are skipped.
- Pause with **Ctrl-C**, not Ctrl-Z or closing the lid. A frozen LLM call can time out and be saved as an error, which counts as "not vulnerable".
- Eight provider errors in a row stop a run (`provider_down`); rerun to resume.
- MCC and pair metrics: `scripts/summarise_final.py` prints pairs; MCC is computed as in §9.
- Re-scoring with prior papers' metrics (CLEAR pairwise, behavior-tree per-CWE): `uv run python scripts/analysis/prior_work_metrics.py`.

---

## 8. Final results and how to read them

### 8.1 Final design on all test sets (`results/thesis/final_20261204/`)

| Test set | Units | F1 | Precision | Recall | Specificity | MCC | Exact CWE (of caught bugs) | Pairs fully correct |
|---|---|---|---|---|---|---|---|---|
| Juliet | 690 | 0.698 | 0.563 | 0.916 | 0.290 | 0.26 | 43.0 % | 22.6 % |
| OWASP (220) | 220 | 0.695 | 0.537 | 0.982 | 0.154 | 0.24 | 86.1 % (88.9 % with child) | — |
| JavaVulBench | 324 | 0.526 | 0.473 | 0.593 | 0.340 | −0.07 | 28.1 % (51.0 % with child) | 6.8 % |
| JavaVulBench, post-cutoff | 108 | 0.524 | 0.458 | 0.611 | 0.278 | — | 27.3 % | 9.3 % |
| All pooled | 1,234 | 0.657 | 0.539 | 0.843 | 0.279 | — | 49.2 % | 17.5 % |

Counts on Juliet: 316 of 345 bugs caught, 245 of 345 safe methods flagged. On OWASP: 108 of 110 caught, 93 of 110 flagged.

### 8.2 Semgrep alone, scored the same way (a unit is flagged if Semgrep reports any finding)

| Test set | F1 | Precision | Recall | Specificity | MCC |
|---|---|---|---|---|---|
| Juliet | 0.476 | 0.672 | 0.368 | 0.820 | 0.21 |
| OWASP 220 | 0.745 | 0.655 | 0.864 | 0.545 | 0.43 |
| JavaVulBench | 0.036 | 0.750 | 0.018 | 0.994 | 0.06 |

### 8.3 Comparison stored in the same run: trusted-only routing (`fast+veto`)

- **Juliet:** F1 0.710, MCC 0.31, pairs correct 27.5 %, against 0.698 / 0.26 / 22.6 % for the final design.
- **OWASP:** both 0.695.
- **JavaVulBench:** identical.
- The final design was fixed before the run, so it stays the headline, and trusted-only is reported next to it. Switching the headline now would be a choice made after seeing test results.

### 8.4 Honest reading (use this framing; it has been checked)

- **Balanced test sets make F1 misleading.** With equal numbers of safe and vulnerable units, flagging *everything* scores F1 0.667. Always show MCC (0 means guessing) and pair accuracy next to F1.
- **What holds:**
  - On Juliet we beat Semgrep (MCC 0.26 vs 0.21; recall 92 % vs 37 %).
  - Exact-CWE naming is strong where Semgrep fires: OWASP 86 %, up from 39 % before Semgrep-guided retrieval.
  - Cost is low: local 8B model, $0, at most 2 calls.
- **What does not hold:**
  - On OWASP, Semgrep alone is better (MCC 0.43 vs 0.24); we pass only 15 % of safe cases.
  - On real CVEs, neither tool separates a bug from its fix. Our MCC is −0.07 and only 6.8 % of pairs are right, below the 25 % a coin flip would give. Present JavaVulBench as a **limitation line**, not a headline row.
- **No memorisation signal:** post-cutoff CVEs score the same as all CVEs (0.524 vs 0.526).

---

## 9. Metric definitions (with formulas)

Counts: TP = bug caught, FN = bug missed, FP = false alarm, TN = safe code passed.

| Metric | Formula | Meaning |
|---|---|---|
| Precision | TP / (TP + FP) | Of all alarms, how many were real |
| Recall | TP / (TP + FN) | Of all real bugs, how many were found |
| Specificity | TN / (TN + FP) | Of all safe code, how much was correctly passed |
| F1 | 2·P·R / (P + R) | Balance of precision and recall (harmonic mean) |
| MCC | (TP·TN − FP·FN) / √((TP+FP)(TP+FN)(TN+FP)(TN+FN)) | −1 to 1; 0 = no better than guessing |
| Exact CWE | caught bugs with pred CWE = gold CWE / caught bugs | CWE naming quality |
| Exact or child | as above, also counting a MITRE child of the gold CWE | Used for OWASP's parent labels |
| Pairs fully correct | pairs where bug flagged AND fix passed / pairs | Strict; flagging everything scores 0 % |
| Pairs both flagged | pairs where both versions flagged / pairs | "Can't see the fix" failure |
| Macro-F1 | mean of per-class F1 | Used by MulVul and CLEAR for CWE naming |
| RRF score | Σ over lists of 1 / (60 + rank) | A CWE in many lists beats one ranked 1st in one list; no weights to tune |
| Wilson lower bound | lower end of a 95 % interval for a proportion | Use when a rule's precision is measured on < 15 units ("5 of 5" fits a true precision of 65 %) |

---

## 10. How we got here: the experiment history

All runs use **Llama 3.1 8B (Q4_K_M) via Ollama**, kept fixed so each difference isolates one component. DeepSeek-R1 14B/32B were tried first and dropped at about 5 minutes per unit.

### 10.1 The build-up ladder, Juliet test (690 units)

| Step | Variant | What was added | F1 | P | R | Spec | Note |
|---|---|---|---|---|---|---|---|
| 1 | V0 / Semgrep | Our 6 regex rules / Semgrep alone | 0.265 / 0.476 | 0.671 / 0.672 | 0.165 / 0.368 | 0.919 / 0.820 | Rules: precise, low recall |
| 2 | V1 | Zero-shot LLM | 0.666 | 0.525 | 0.910 | 0.177 | Exact CWE only 12 % |
| — | V2 | 3 static few-shot examples | 0.542 | 0.575 | 0.513 | 0.620 | **Negative**: fixed examples over-anchor the 8B model |
| 3 | V3 | RAG over MITRE KB (+ graph) | 0.698 | 0.564 | 0.916 | 0.293 | Exact CWE 12 % → 32 %; every label inside the KB. Graph off: F1 0.682, family match 0.481 → 0.440 |
| 4 | V3a | Retrieval-matched few-shot pair | 0.704 | 0.543 | 0.997 | 0.162 | Example *selection* beats example count |
| 5 | V4 | MITRE Java code examples | 0.714 | 0.577 | 0.939 | 0.310 | Specificity +15 points |
| — | V7 | Rule-based validator | 0.698 | 0.564 | 0.916 | 0.293 | No-op on 8B |
| 6 | V9 | Semantic LLM critic | 0.713 | 0.580 | 0.925 | 0.330 | Overturned 13 of 563 (7 false alarms, 6 real bugs). The Dec 1 pipeline |
| — | V9 + regex fast path | weak-crypto regex skips call 1 | 0.720 | — | 0.939 | — | Replaced by the Semgrep fast path |
| 7 | V10 | Code index (UniXcoder) + sink window | 0.710 | 0.581 | 0.913 | 0.342 | Exact CWE 39.5 % → 49.5 % |
| 8 | Final | Semgrep as agent 1 + fast path + veto | 0.698 | 0.563 | 0.916 | 0.290 | OWASP exact CWE 39 % → 86 % |

In the deck the steps are numbered 1-8 (graph links folded into step 3).

### 10.2 Retrieval-only checks on dev (no LLM)

The table shows how often the true CWE is ranked first / in the top 5 (`results/thesis/v10_20261203/retrieval_check_dev.json`):

| Retrieval | Juliet dev | OWASP dev |
|---|---|---|
| Prose only (V9 window) | 26 % / 63 % | 25 % / 29 % |
| + code index | 43 % / 73 % | 27 % / 29 % |
| sink window + code (V10) | 39 % / 75 % | 36 % / 47 % |
| + all Semgrep findings | 38 % / 80 % | 84 % / 95 % |

- **The code index helps mostly on Juliet** because 138 of its 197 examples are Juliet-style code: median similarity is 0.88 on Juliet against 0.41 on OWASP.
- **Semgrep findings help mostly on OWASP**, where Semgrep fires often.

### 10.3 The V10 run (2026-12-03, `results/thesis/v10_20261203/`)

- **Dev picks:** the V10 retrieval was kept. The structured critic was rejected (§11).
- **Juliet test:** F1 0.710.
- **OWASP 919:** F1 0.648, specificity 0.088, against Semgrep alone 0.767. This result motivated adding Semgrep, and the thesis must say so.

### 10.4 Semgrep as agent 1 (2026-12-04)

- **Trust rules on dev** (`pick_semgrep_trust.py`): 4 rules were ≥ 90 % precise over ≥ 5 dev units (`des-is-deprecated`, `desede-is-deprecated`, `use-of-sha1`, `weak-random`).
- **Semgrep's own `confidence` metadata does not predict precision:** `use-of-default-aes` is labelled HIGH but measured 0.32, and `weak-random` is labelled LOW but measured 1.00.
- **The user chose simple routing:** any finding → critic only, with the veto kept. It is simpler, and the dev estimate gave the same F1 as trusted-only routing.

### 10.5 Final run (2026-12-04): see §8

### 10.6 Twin margin (measured, not adopted)

- **Definition:** margin = best similarity to a vulnerable example of the predicted CWE − best similarity to a safe example. Overturn "vulnerable" when margin < −t and the closest example is ≥ 0.6 similar.
- **On dev:** Juliet AUC 0.77, OWASP AUC 0.49 (no signal).
- **On held-out Juliet** (258 units, `pick_margin.json`):

| Setting | F1 | Recall |
|---|---|---|
| No margin rule | 0.694 | 0.907 |
| t = 0.05 | 0.753 | 0.853 |
| t = 0.10 | 0.720 | 0.868 |

- **Decision:** not adopted. Every setting broke the 2-point recall limit fixed before the run. It is reported as a measured trade-off and as future work.

---

## 11. Ideas tried and rejected (do not re-propose without new evidence)

| Idea | Evidence | Where |
|---|---|---|
| Static few-shot examples | V2 F1 0.542 < zero-shot 0.666 | §10.1 |
| Rule-based validator | V7 identical to V3 | §10.1 |
| Stricter structured critic (data source / sanitised fields) | Cut false alarms but Juliet dev recall 0.89 → 0.67; said "finding wrong" on 101 of 102 OWASP findings | `v10_20261203/pick_critic.json` |
| Overturn when LLM is "≥ 80 % sure" | LLM confidences are uncalibrated (0.8 on 176 of 276 dev units); cut-offs 0.6–0.9 lost most recall | §10.3 |
| Gate on code similarity ≥ 0.25–0.3 | Drops real bugs as fast as false alarms (OWASP AUC 0.56) | `scripts/analysis/twin_margin_probe.py` era |
| Twin margin rule | Recall cost above limit on held-out | §10.6 |
| OWASP dev in the code index | Near-copies of test (leakage) | §4.2 |
| Real-CVE set via commit fetcher | Replaced by JavaVulBench | §4.4 |
| DeepSeek-R1 14B/32B | ~5 min per unit | §10 |
| Second graph hop | Adds 7 very broad CWEs | §5.1 |

Future work, kept out of scope: model-tier routing (small vs big LLM), confidence-tiered output (A/B/C), cross-family hold-out evaluation, multi-file taint analysis, other languages, more CWEs. Do not confuse model-tier routing with confidence tiering.

---

## 12. Prior work and how we compare

All facts were checked against the PDFs in `ResearchPapers/` or the arXiv HTML. **Re-read the PDF before putting any paper fact on a slide**; earlier summaries were wrong (MultiVer is Python, not C/C++; HeterogenousMAS costs $0.002 per sample, not $0.50).

### 12.1 The four papers in the literature survey (deck slides 4–5)

| Paper | Architecture | Data and result | Limits we stress | What we took |
|---|---|---|---|---|
| **HeterogenousMAS** (Wang, AAMAS 2026) [3] | 3 cloud DeepSeek-V3 experts in parallel (code structure, security patterns, debugging) + 1 local Qwen3-8B verifier. The verifier has **no retrieval**: it cross-checks the 3 reports against the code (consistency, evidence for each claim, missed bugs) and returns ACCEPT/CHALLENGE/REJECT, overriding the majority vote | Juliet C/C++, 262 samples, 14 CWEs: F1 77.2 % (P 62.9 %, R 100 %). The verifier cut false alarms 119 → 78 of 130 safe samples. $0.002 per sample | 4 LLM calls, 3 of them to the cloud (code leaves the company); small test set. Do not call it "expensive": it is cheap per sample | Verify-after-reasoning (our critic); a small local model is enough to check |
| **MulVul** (Wu et al., arXiv 2601.18847) [4] | GPT-4o router picks the top-3 **categories** (not CWEs) from about 10; only the 3 matching category detectors (GPT-4o) run and name the exact CWE. Combined by **union**: any detector's CWE counts. The KB is PrimeVul's **training split** (real labelled C/C++ functions), described with SCALE (LLM comments on the syntax tree), embedded with UniXcoder; the router searches the whole KB, the detectors use contrastive retrieval (own category, clean code, other categories). Prompts are tuned offline by trial and error: Claude Opus 4.5 writes, GPT-4o tests | PrimeVul (C/C++, 130 CWEs across 10 families): Macro-F1 34.8 % (P 27.9 %, R 46.2 %), 41.5 % above the best previous system | 4 GPT-4o calls plus an LLM step for SCALE; costly prompt search; every new CWE needs labelled data, a KB rebuild and re-tuning. PrimeVul is large, so do not call its test set small | Family-to-exact-CWE (we use MITRE's links); code similarity with UniXcoder |
| **MultiVer** (Rajan, ICML 2026) [5] | 4 agents (security, correctness, performance, style); each uses patterns → RAG (5 examples + 3 specs from 1,199) → Claude Opus 4.5. The security agent calls the LLM 3× (majority vote); correctness calls it only if patterns find nothing; style never calls it, giving **4–5 calls**. Union vote (a rule, not an LLM call) | PyVul, 202 Python samples: F1 61.4 % (P 48.8 %, R 82.7 %); also SecurityEval (121), 323 samples in total. $0.46 and 55 s per sample | Cost and speed; half its alarms are false; small test sets | Skip the LLM where patterns are reliable (our fast path) |
| **CLEAR** (Yun et al., arXiv 2608.03134) [6] | A knowledge graph built by an LLM from the **training split's** past CVE fixes (entry point → precondition → root cause → fix intent). All 4 agents are gpt-4o-mini: the Collector (several LLM calls, finds similar past bugs with MiniLM) → Claim → Critic → Judge | Java-Pair: 66 real CVE pairs (training 214, from CVEfixes + MegaVul + CleanVul): 21.4 % of pairs fully correct, CWE Macro-F1 24.5 %; PrimeVul pairs 19.2 %. It calls both versions safe in 58 % of pairs | ≥ 4 cloud calls; needs labelled past fixes (only 214 for Java); 66 test pairs; never tested on a new dataset | The pair-accuracy metric; the closest Java work (retrieval, critic, MiniLM) |

Their knowledge versus ours: CLEAR and MulVul retrieve **specific past bugs from their own training split**. Ours retrieves **weakness types from MITRE's public catalog**, plus a small set of Juliet-dev examples, so its core needs no labelled history and no LLM to build.

### 12.2 Other Java work (for Q&A, not on the survey slides)

- **TriVul:** CodeQL/Semgrep + LLM roles, CWE-Bench-Java F1 0.374.
- **QASecClaw:** Semgrep + LLM filter on OWASP, F1 0.909 against Semgrep's 0.784 on all 2,740 cases. We trail it on OWASP.
- **Sifting the Noise** (ISSTA 2026): LLM agents filter SAST false alarms well only with strong models.
- **Behavior-tree paper** (arXiv 2609.01758): one local Mistral 24B on Juliet Java. Detection F1 0.67 / 0.59, against our 0.698; exact-CWE F1 0.56–0.57, against our roughly 0.36–0.45.
- **IRIS:** CodeQL + LLM, introduced CWE-Bench-Java.

### 12.3 Positioning statement (checked)

> Combining a rule tool with an LLM is not new. Our contribution is deciding per weakness when to trust the rule and when to trust the LLM, on a local 8B model, with retrieval from MITRE's CWE catalog and its hierarchy, evaluated honestly on three Java benchmarks. No system here beats all others: ours wins on cost, locality and call count, beats Semgrep on Juliet, and names CWEs well, but its false-alarm rate is high and it fails on real CVEs.

If asked "why mostly C/C++ papers?": the papers were chosen for their **architecture**, which is language-independent. CLEAR covers Java, and TriVul and QASecClaw are the Java systems known to us. None retrieves from MITRE's hierarchy on a local model. Do not say "nobody has done this in Java".

---

## 13. The seminar deck: how it is built and how to edit it

- **File:** `docs/Richa_Verma_Progress_Seminar.pptx`, 27 slides, 16:9, Calibri, navy header and footer bars, Ankit's template style (`sample_Ankit_Thesis_Progress_Seminar.pptx`).
- **The `.pptx` is the source of truth.** `scripts/build_seminar_pptx.py` generated the deck up to commit `f86170a`, but the user has since edited it in PowerPoint, and a slide was removed and steps renumbered by in-place scripts (`scripts/deck_edits/`). **Never rebuild from the generator** unless the user asks and every manual edit is first copied into it; a rebuild would erase her work.
- **Editing procedure:**
  1. Check for `docs/~$Richa_Verma_Progress_Seminar.pptx`. If it exists, PowerPoint has the file open. Ask whether she has unsaved edits, because her next save overwrites anything you write.
  2. If the file differs from the last commit, **commit her version first** (`git add docs/…pptx && git commit -m "Deck: Richa's PowerPoint edits"`).
  3. Edit in place with python-pptx, replacing text inside runs so formatting is kept. Save your script under `scripts/deck_edits/` so it can be rerun on her next save.
  4. Render and check for overflow: no LibreOffice is installed. Render with PIL using PowerPoint's fonts from `/Applications/Microsoft PowerPoint.app/Contents/Resources/DFonts/`. A renderer like the one used before is easy to rewrite: draw shapes, wrap text with Calibri metrics, and flag frames whose text exceeds their height.
  5. Tell her to close PowerPoint without saving and reopen the file.
- **Current slide order:**

| Slide | Content |
|---|---|
| 1 | Title (`<Date of seminar>` still a placeholder) |
| 2 | Outline |
| 3 | Introduction |
| 4–5 | Literature survey (HeterogenousMAS, MulVul; MultiVer, CLEAR) |
| 6 | Juliet dataset |
| 7 | OWASP dataset |
| 8 | Knowledge base and graph ablation |
| 9 | Build-up overview (steps 1–8) |
| 10–17 | Step slides 1–8 (step 8 = Semgrep as agent 1, final pipeline) |
| 18 | Architecture flow diagram |
| 19 | Fast-path options |
| 20 | Results: Juliet and OWASP vs Semgrep, with MCC |
| 21 | Explainability example (final-run unit, fast path) |
| 22 | Prior-work comparison table |
| 23 | Where we stand |
| 24 | Future work |
| 25–26 | References [1]–[16] |
| 27 | Thank you |

- **References** are numbered in order of first citation:
  - [1] MITRE CWE, [2] Cybersecurity Ventures, [3] HeterogenousMAS, [4] MulVul, [5] MultiVer, [6] CLEAR
  - [7] Juliet, [8] OWASP Benchmark, [9] Semgrep, [10] Llama 3, [11] Ollama, [12] RAG (Lewis), [13] Sentence-BERT, [14] RRF (Cormack), [15] UniXcoder, [16] JavaVulBench
  - If you add a citation, renumber.
- **Style rules the user set:**
  - **Survey cells:** "F1 (precision, recall) on <dataset>" only. No improvement claims or extra benchmarks; say those aloud instead.
  - **Survey limitations:** stress cost, number of LLM calls, cloud dependence and small test sets; don't stress the language.
  - **Jargon:** define every term on first use.
  - **Variant codes:** plain English on slides; codes like V9/V10 stay out.
  - **Honesty:** disclose post-hoc decisions such as Semgrep being added after the first OWASP run.
- **Known open wording issue:** the slide 8 seeds line says "7 broader CWEs (…94, 20, 835)". Only 79, 22, 798 and 502 are broader parents; 94, 20 and 835 come from real-CVE data. Suggested text: "The 23 we evaluate, 4 broader CWEs they map to (CWE-79, 22, 798, 502) and 3 from real Java CVEs (CWE-94, 20, 835)." It was left as she wrote it; ask before changing it.

---

## 14. Open work and next steps

| Priority | Task | Notes |
|---|---|---|
| Now | Seminar date on slide 1; slide 8 wording | Ask the user |
| High | **Make the critic able to reject findings** | It overturned 0 of 334 Semgrep findings. Ideas, all to be tuned on dev and confirmed on held-out Juliet: compare several independent opinions as HeterogenousMAS does (disagreement gives the critic something to act on); ask "is each claim backed by specific code lines?"; let it see the safe twin; try a different model family for the critic |
| Medium | Run all 919 OWASP cases, or all 2,740, with the final design | Direct QASecClaw comparison; ~2.3 h / ~6.3 h in the user's terminal |
| Medium | Real CVEs | Methods get tainted data as parameters; the calling code is needed (interprocedural analysis) |
| Low | Compare 2–3 code embedding models with UniXcoder on retrieval alone | ~10 min per model, no LLM |
| Low | Thesis write-up of the final results | Use the §8.4 framing |

Before any new experiment: decide its acceptance rule **before** running it (as was done for retrieval, the critic and the margin), on dev or held-out data, and record the rule in this file.

---

## 15. Rules for agents

1. **Never tune on test.** Fix the decision rule on dev or held-out data before a test run, and report post-hoc changes as post-hoc.
2. **No invented numbers.** Every number must come from a file in `results/` or `data/splits/`. Quote the file. Re-read paper PDFs before quoting them.
3. **Report F1 with MCC and pair accuracy** on balanced sets; F1 alone flatters every system.
4. **Small samples:** report the raw rate and a Wilson lower bound when n < 15, and compare a rule with what the LLM already gets on the same units.
5. **Long runs go in the user's terminal** (§6). Give the exact command with `caffeinate -i`, and the resume and pause instructions.
6. **Never commit** `.env`, `.cache/`, `data/benchmarks/downloads/`, zip files, Semgrep rule files or `.venv/`. `pyproject.toml` and `uv.lock` have the user's uncommitted `pymupdf` change; leave them alone unless asked.
7. **Deck:** follow §13. Commit her saves before editing, never rebuild from the generator, and never overwrite unsaved PowerPoint work.
8. **Locked decisions stay locked:** the 8B model, the final design, the dataset splits and the rejected ideas (§11). Raise a concern once, then follow the user's decision.
9. **Ask first** before changing CWEs, splits, the sanitizer, the output schema, adding a dataset or dependency, or spending a long LLM run.
10. **Tests:** `uv run pytest -q` must pass (166 tests) before committing code; run `uv run ruff check src tests scripts`.
11. **Git:** commit locally with clear messages. Do not push; the host has no GitHub credentials. Never rewrite pushed history.
12. **Explaining things to the user:** plain words, a concrete example from this repo, formulas when asked, and a short "how to say it" line for slides.

---

## 16. Repository map

| Path | Contents |
|---|---|
| `src/cwe_vuln/dataset/` | Loaders (Juliet closures, OWASP + scrubber, Vul4J, CVEfixes), `sanitize.py`, `splits.py` |
| `src/cwe_vuln/knowledge/cwe_xml.py` | MITRE XML parser, seeds, 1-hop expansion, KB builder |
| `src/cwe_vuln/retrieval/` | MiniLM embedder, `HybridRetriever` (RRF), `code_index.py` (UniXcoder) |
| `src/cwe_vuln/sast/semgrep.py` | Semgrep runner, pinned packs, finding mapping |
| `src/cwe_vuln/llm/provider.py` | OpenAI-compatible provider (Ollama), temperature 0, 90 s timeout |
| `scripts/run_v10_pipeline.py` | **Final runner** (all datasets and decision layers) |
| `scripts/v10_common.py` | Splits registry, loaders, sink window, code/safe index builders, critic rules, Semgrep families, `score()` |
| `scripts/run_final.sh` | Final chain |
| `scripts/build_semgrep_evidence.py`, `pick_semgrep_trust.py`, `pick_margin_rule.py`, `summarise_final.py` | Evidence, trust/veto rules, margin pick, summary |
| `scripts/make_splits.py`, `check_splits.py`, `make_juliet_holdout.py`, `make_javavulbench_split.py`, `make_owasp_test_extended.py` | Splits |
| `scripts/run_v0…v9_*.py`, `run_rule_routed_pipeline.py` | Ladder runners (history) |
| `scripts/analysis/` | Probes: `prior_work_metrics.py`, `twin_margin_probe.py`, `javavulbench_scope.py`, retrieval checks |
| `scripts/build_seminar_pptx.py` | Deck generator (out of date, §13); `scripts/deck_edits/` holds in-place edit scripts |
| `data/splits/` | All split files; `data/cwe/knowledge.json` is the KB |
| `results/thesis/final_20261204/` | **Final results** |
| `results/thesis/v10_20261203/`, `semgrep_evidence/`, `twin_margin/`, `overnight_20261201_010034/` | Earlier runs, evidence, probes |
| `progress.md` | Detailed task log and plans (§5a has the 2026-12-03/04 detail) |
| `docs/dataset.md` | Dataset rules (Juliet/OWASP split details) |
| `ResearchPapers/` | Prior-work PDFs |

---

## 17. Decision log

Newest first. To change a decision, add an entry; don't edit old ones.

| Id | Date | Decision | Reason |
|---|---|---|---|
| D-024 | 2026-12-10 | Deck: removed the CWE-graph step slide; graph folded into the KB slide and step 3; steps renumbered 1–8 | User request; graph is part of retrieval, not a separate stage |
| D-023 | 2026-12-07 | Results slides show Juliet + OWASP with MCC; JavaVulBench only as a limitation line | OWASP adds credibility; JavaVulBench shows no skill (MCC −0.07) |
| D-022 | 2026-12-07 | Literature survey = HeterogenousMAS, MulVul, MultiVer, CLEAR (Saju et al. dropped) | CLEAR is the closest Java work |
| D-021 | 2026-12-04 | Final OWASP numbers on the 220-case split, not 919 | Run time; 220 is the original split |
| D-020 | 2026-12-04 | Twin-margin rule not adopted | Held-out recall drop > 2 points for every candidate |
| D-019 | 2026-12-04 | Final design: Semgrep agent 1, all findings in retrieval, any finding → critic only, veto on | Simpler; dev F1 equal to trusted-only routing |
| D-018 | 2026-12-04 | JavaVulBench 162 pairs added as a test-only real-CVE set; post-cutoff subset reported | Real code; no fetcher needed |
| D-017 | 2026-12-04 | Juliet held-out slice (129 pairs) for validating dev-tuned rules | Avoid tuning and validating on the same dev units |
| D-016 | 2026-12-04 | Semgrep community rules replace the 6 regex rules (added after the first OWASP test run; disclosed) | Regex fired on too few units; OWASP false alarms |
| D-015 | 2026-12-03 | Structured critic rejected; legacy critic kept | Recall collapse on dev |
| D-014 | 2026-12-03 | V10 retrieval adopted: sink-centred window + UniXcoder code index; KB +614, 501, 349 (60 entries) | Dev exact-CWE gain; OWASP coverage |
| D-013 | 2026-12-01 | V9 (V4 + semantic critic) chosen; regex fast path for weak crypto | Best Juliet F1 at the time |
| D-012 | 2026-11-26 | Sanitizer maps role identifiers to `memberN` and replaces CWE ids in strings | Label hints in 74 of 966 units |
| D-011 | 2026-11-26 | No normalised code shared between Juliet dev and test | 29 cross-split duplicates in the first draft |
| D-010 | 2026-11-26 | Results from earlier data are not compared with the new split | Different data and sanitizer |
| D-009 | 2026-11-26 | Real-CVE set of 178 CVEs defined (later replaced by JavaVulBench, D-018) | Generalisation |
| D-008 | 2026-11-26 | OWASP 1.2 stratified: 5+5 dev, 10+10 test per category | Standard SAST benchmark |
| D-007 | 2026-11-26 | Juliet: 6 dev and 15 test pairs per CWE | Budget vs interval width |
| D-006 | 2026-11-26 | Juliet split by source/sink combination (flow variant if < 4 combos), ~30 % to dev, seed 13 | Avoid template leakage |
| D-005 | 2026-11-26 | No train split; dev for tuning, test for reporting | Nothing is trained |
| D-004 | 2026-11-26 | Juliet units are same-file closures; multi-file variants excluded | Helpers carry sources and sinks |
| D-003 | 2026-11-26 | Juliet 1.3 from the find-sec-bugs mirror at `b2c6df37` | Verified identical to NIST |
| D-002 | 2026-11-26 | 23 Juliet CWEs in 8 families | Attacker-controlled input required |
| D-001 | 2026-11-26 | Scope: security weaknesses only | Thesis topic |
| D-000 | before 2026-11 | SAST is evidence; every unit gets at least one LLM call; invalid JSON retries once | Earlier phases |

---

## 18. Glossary

- **CWE:** Common Weakness Enumeration, MITRE's catalog of software weakness *types* (956 in v5.0), e.g. CWE-89 SQL injection. **CVE:** one specific vulnerability in one product, usually tagged with a CWE.
- **SAST / DAST:** Static / Dynamic Application Security Testing (reading code vs testing the running app).
- **Semgrep:** a rule-based SAST tool; we use its free engine and community rule packs.
- **RAG:** retrieval-augmented generation: fetch relevant knowledge and put it in the LLM's prompt.
- **MiniLM / UniXcoder:** text and code embedding models (turn text or code into vectors compared by cosine similarity).
- **RRF:** Reciprocal Rank Fusion, merges ranked lists by summing 1/(60+rank).
- **Few-shot pair:** one vulnerable method and its fixed version, shown to the LLM as worked examples.
- **Fast path / normal path:** 1 LLM call (critic checks Semgrep's finding) vs 2 calls (reasoning, then critic).
- **Veto:** drop an LLM alarm in families where Semgrep is near-complete but found nothing.
- **G2B / B2G / plain:** Juliet safe-version types (good source; bad source sanitised before the sink; safe API).
- **Dev / test / held-out:** tuning data / reporting data used once / extra unused data for validating dev-tuned rules.
- **Post-cutoff:** CVEs published after the LLM's training data ends, so it cannot have memorised them.
- **MCC, specificity, pair accuracy:** see §9.
- **M1 / M2 (explainability scorecard):** M1 = share of predicted CWEs that exist in our KB; M2 = share whose CWE is in the gold CWE's MITRE family (§19.3).
- **Model-tier routing vs confidence tiering:** routing = sending easy units to a smaller LLM (future work F1); tiering = labelling outputs A/B/C by cross-agent agreement (future work F2). Never conflate them.

---

## 19. Appendix: earlier context carried over

Content from `.kiro/steering/project_context.md` and `docs/DESIGN_LOCKED.md` (both 2026-12-01) that is not covered above. Numbers are copied from those files, which took them from `results/thesis/ladder_llama31-8b_strat46/` and `results/thesis/overnight_20261201_010034/`.

### 19.1 Reference repository

- `/Users/richavrm/.kiro/crew/workspace/attu-gullu-thesis/rag-multiagent-cwe-vuln/` is a mirror of an earlier state of this project. **Do not edit it**; work only in `/Users/richavrm/Downloads/rag_research/`.

### 19.2 Stratified-dev ladder (46 pairs, 2 per CWE, Llama 3.1 8B) and what it taught

| Variant | F1 | Notes |
|---|---|---|
| V0 rule-only | 0.246 | specificity 0.913 |
| V1 zero-shot | 0.672 | 31.8 % of predicted CWE ids were not in the KB (M1 = 0.682) |
| V2 static few-shot | 0.450 | regression; plain-pair F1 fell to 0.000 |
| V3 RAG + graph | 0.650 | M1 = 1.000, M2 = 0.564 |
| V3_nograph | 0.661 | M2 drops to 0.475 |
| V3a dynamic few-shot | 0.698 | pre-V4 best; plain-pair F1 0.909 on this small sample |
| V7 + rule validator | 0.650 | no-op on 8B (no downgrades) |

Lessons that still apply:
1. **Small samples overstate per-pair-type results.** V3a's plain-pair F1 was 0.909 on the stratified sample (n = 12 plain units) but 0.514 on full dev (n = 36). Per-pair-type F1 on small samples has about ±25 points of uncertainty: directional only. Thesis numbers come from full dev or full test.
2. **Ladder stability check:** V3a full dev F1 0.685 was within 0.013 of the stratified 0.698, so overall F1 on 46 pairs is a usable quick signal; per-type numbers are not.
3. **Graph expansion is pair-type-asymmetric:** it helps plain pairs and hurts G2B pairs. Its net effect is small; the finding stands, don't relitigate it.
4. **Dynamic beats static few-shot by a wide margin:** +16.2 F1 on test (0.704 vs 0.542) and +24.8 on stratified dev. Example *selection* matters more than example count.

### 19.3 Explainability scorecard (post-hoc, no LLM)

- `scripts/explainability_scorecard.py` computes M1 and M2 over existing result JSONs; output `results/thesis/explainability_scorecard.md` (22 variant × split files at the time).
- **M1 (CWE-in-KB rate):** V1 0.682 → V3 and later 1.000. Retrieval anchors the LLM to catalog CWEs.
- **M2 (family match):** graph adds +4.1 points (V3 vs V3_nograph on test: 0.481 vs 0.440).
- **M3–M5** (reason quality, line grounding, etc.) need the LLM's reason text saved per unit; they were left as future work.

### 19.4 Ladder scripts (history; all support `--split dev | test | dev_strat46` and `--split-file <path>`)

| Script | Variant |
|---|---|
| `scripts/make_dev_stratified.py` | builds the 46-pair stratified dev sample |
| `scripts/run_v0_baseline.py` | V0 regex rules only |
| `scripts/run_v1_zeroshot.py` | V1 zero-shot |
| `scripts/run_v2_fewshot.py` | V2 static few-shot (3 synthetic examples) |
| `scripts/run_v3_rag.py`, `scripts/run_v3_nograph.py` | V3 RAG, with and without the graph |
| `scripts/run_v3a_dyn_fewshot.py` | V3a retrieval-matched few-shot |
| `scripts/run_v4_rag_with_code.py` | V4 + MITRE Java code (holds the primary `SYSTEM_PROMPT`) |
| `scripts/run_v7_fullpipeline.py` | V7 rule-based validator |
| `scripts/run_v8_semantic_validator.py` | V8 semantic critic without code chunks; superseded by V9; holds `CRITIC_SYSTEM_PROMPT` |
| `scripts/run_v9_full_pipeline.py` | V9 = V4 + critic (commit `8dc9269`) |
| `scripts/run_rule_routed_pipeline.py` | V9 + regex fast path; holds `ROUTED_CRITIC_SYSTEM_PROMPT` |
| `scripts/score_semgrep_vs_juliet.py` | method-level Semgrep scorer on Juliet |
| `scripts/overnight_chain.sh` | 13-step 2026-12-01 chain; if rerun, use `uv pip install semgrep` instead of `pip install semgrep` |

### 19.5 Regex fast path detail (2026-12-01, replaced by the Semgrep fast path)

- **Rule choice on dev:** `weak_crypto_algorithm` was the only regex rule ≥ 90 % precise on Juliet dev (11 vulnerable hits, 0 safe); the others were 0–68 % precise.
- **Dev (276):** F1 0.630 → 0.673, recall 0.696 → 0.768, no new false alarms.
- **Test (690, run once after the rule was fixed):** TP 319 → 324, FP 231 unchanged, recall 0.925 → 0.939, F1 0.713 → 0.720; exact-CWE count unchanged (126). The critic kept all 26 routed findings.
- **Time saved:** 73 s of 72 min, so the benefit was recall, not speed.
- Every unit still got at least one LLM call (the critic), keeping the "always call the LLM" principle.
- Results: `results/thesis/rule_routed/rule_routed_juliet_{dev,test}.json`.

### 19.6 Future-work items with their costs and reasons

| # | Item | Why deferred / estimate |
|---|---|---|
| F1 | Model-tier routing: a small LLM (e.g. qwen2.5:3b) for evidence-confident cases, the big one otherwise | Needs a second model, routing logic and a confidence score; ~3 h code + ~2 h runs |
| F2 | Confidence-tiered output: A = all agents agree (report), B = disagree (human review), C = weak evidence | Post-processing only, ~30–60 min, no new LLM runs; if not done, it stays a future-work slide line |
| F3 | Cross-family generalisation: hold out N of the 8 families during tuning | Examiner review §1.2; ~3 h code + ~45 min LLM |
| F4 | Real-CVE evaluation | Partly done via JavaVulBench (§4.3); the original 178-CVE plan needed a git fetcher |
| F5 | Multi-file / interprocedural taint | Multi-file Juliet variants are excluded; many real CVEs cross files; large architectural change |
| F6 | Other languages (Python, C++) | Architecture is language-agnostic, but rules, KB building and the few-shot picker are Java-specific |
| F7 | More CWEs (deserialisation CWE-502, access control, …) | Needs KB entries, Java examples and labelled test data |

### 19.7 Model choice rationale (do not re-litigate)

- **Llama 3.1 8B:** fast (about 2.6 s per unit in early runs, 5.1 s in the final pipeline with longer prompts), reliable JSON output, open weights (reproducible).
- **DeepSeek-R1 14B and 32B** were pulled first and removed to free disk: their reasoning traces took about 5 minutes per Juliet unit. That slowdown is itself a finding that motivates future model-tier routing.
- **One model for the whole ladder**, so each step's difference isolates one component. A model swap would require rerunning earlier steps.

### 19.8 Timeline

| Date (IST) | Milestone |
|---|---|
| 2026-11-26 | Splits built (23 CWEs; Juliet 345 test / 138 dev pairs; OWASP 220 / 110; 178 real CVEs defined) |
| 2026-11-27 | Cross-session planning; first `progress.md` |
| 2026-11-29 | Juliet closure loader fix; KB rebuilt from MITRE 5.0 (57 entries); V0 and V1 on full dev and test |
| 2026-11-30 | 46/92-pair stratified ablation (V0–V7, V3a, V3_nograph); V3a best before V4 |
| 2026-12-01 | V4 built; overnight chain; V9 chosen (test F1 0.713); regex fast path (0.720); Semgrep baseline (0.476); first deck draft (`docs/PPT_PROGRESS_SEMINAR_DRAFT.md`) |
| 2026-12-02 | Literature review of Java prior work; CLEAR added; research tasks planned |
| 2026-12-03 | V10: code index + sink window; structured critic rejected; OWASP 919 run (F1 0.648) |
| 2026-12-04 | Semgrep as agent 1; final design fixed; final runs (§8); JavaVulBench added |
| 2026-12-07 to 12-10 | Deck rebuilt around the final design; user's manual edits; graph slide removed, steps renumbered |
| 2026-12-17 | This file written |

### 19.9 Working with the user (Richa)

- New to research, writes code daily: full technical depth is fine, but define each new concept, then show it in this project's code or data.
- Tables and diagrams work better than long prose. When she asks "what is X?", show X in our actual files, not just a definition.
- When she makes a decision, follow it; state a concern at most once.
- Standing preferences: beginner-level research explanations; batch corrections into one commit; verify claims against real sources instead of memory; slides in plain English with every term defined; numbers tied to the mechanism behind them (cost ↔ number of LLM calls).
