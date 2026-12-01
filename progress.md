# Thesis progress & plan

**Project:** RAG-Augmented Multi-Agent LLM Framework for Explainable Software Vulnerability Detection Using CWE Knowledge Bases
**Student:** Richa Verma (25MCSS02) · **Advisor:** Dr. Akshay Pandey · **IIITDM Jabalpur**
**This file:** rolling log of what's locked, what's open, and the ablation plan the examiner's review (`Richa.docx`) called for.
**Last updated:** 2026-11-29

---

## 1. Dataset (locked)

Full reference: `/Users/richavrm/Downloads/rag_research/docs/dataset.md`.
Checks: `/Users/richavrm/Downloads/rag_research/data/splits/check_report.md` (20 checks pass).

### Evaluation universe

| Tier | Dataset | Role | Dev (tunable) | Test (one-shot) |
|---|---|---|---|---|
| A — synthetic, paired | NIST Juliet 1.3 (23 CWEs, 7,853 eligible units in pool) | Fair per-CWE comparison | **138 pairs** (276 units) | **345 pairs** (690 units) |
| B — synthetic, web | OWASP Benchmark 1.2 | Generalization across code style | 110 cases | 220 cases |
| C — real CVEs | CWE-Bench-Java (120) + Vul4J (58, filtered) | Realism | 0 (deliberate) | 178 CVEs (~356 units) |
| **Total test workload** | | | **386 dev units** | **~1,266 test units** |

### 23 CWEs in scope (9 families)

Injection (89, 78, 90, 643), header/format (113, 134), XSS (80, 81, 83), path traversal (23, 36), untrusted-input-controls-behavior (601, 470, 15), resource exhaustion (400, 789, 606), weak crypto (327, 328, 338), credentials (259, 321, 319).

Covers 5 of the 2025 CWE Top 25. Real-CVE set adds 7 more CWE ids not in Juliet (CWE-94, 20, 835, 19, 254, 264, 310).

### Hard rules

- **Dev** = 138 Juliet pairs + 110 OWASP cases. Prompts, thresholds, few-shot picks, retrieval parameters tuned here only.
- **Test** = 345 Juliet + 220 OWASP + 178 CVEs. Touched once per variant to report results.
- **Never put test-side units into the KB.** Fingerprint check in `scripts/check_splits.py` J10 enforces this.

---

## 2. Environment

### Runtime

| Component | Version / choice |
|---|---|
| Python | 3.11+ via `uv` |
| Package layout | `/Users/richavrm/Downloads/rag_research/` (see `AGENTS.md`) |
| Lint / test | `uv run ruff check`, `uv run pytest` (LLM mocked, no key needed) |
| CLI entry points | `cwe-vuln-pipeline`, `cwe-vuln-eval --suite <name>`, `cwe-vuln-ui` |

### LLMs available

| Tier | Model | Context | Cost | Use for |
|---|---|---|---|---|
| Hosted | Groq Llama-3.x | 8k–128k | **200,000 tokens/day free tier** | High-signal cases + ambiguous cases via routing |
| Local | Ollama (Llama 3.1 8B, DeepSeek-Coder 7B) | 8k–32k | Free (laptop) | Low-signal cases via routing; V1–V5 ablation development |
| Fallback (no LLM) | Template reasoner | — | Free | V0 baseline, pipeline smoke tests |

### Retrieval / KB stack (planned)

| Component | Choice | Rationale |
|---|---|---|
| Embedding model | `BAAI/bge-base-en-v1.5` (768-dim) | Free, local, strong English baseline |
| Code-aware embedder (later) | `jinaai/jina-embeddings-v2-base-code` | For code-example chunks in V4+ |
| Vector index | FAISS flat (local file) | Zero infra for thesis scale (~2–3k chunks) |
| Keyword index | `rank_bm25` Python lib | Hybrid signal fused via RRF |
| Graph | `networkx` in-memory | 1-hop expansion over CWE ChildOf/ParentOf/PeerOf |
| Fusion | Reciprocal Rank Fusion, k=60 | No training, robust across score scales |

### Knowledge base layers (open, see §4)

| Layer | CWEs | Chunks estimate | Status |
|---|---|---|---|
| L1 minimal | 23 eval + 1-hop neighbors ≈ 60 | ~480 | **MVP target** |
| L2 practical | L1 + CWE Top 25 + real-CVE CWEs + top-level security categories of CWE-699 ≈ 200 | ~2,800 | Headline eval target |
| L3 comprehensive | All software CWEs from CWE-699 (~700) | ~10,000 | Ablation only |

---

## 3. Ablation plan — the V0 → V8 ladder

Every variant runs on the **same 345 Juliet + 220 OWASP + 178 real-CVE test units**. Each step adds exactly one component so the delta tells you that component's contribution.

| # | Variant | What changes from previous | Question it answers |
|---|---|---|---|
| **V0** | Rule-based detector (no LLM) | baseline | Does the rule baseline work at all? |
| **V1** | Zero-shot LLM | add LLM, no examples, no retrieval | Does the LLM add anything over rules? |
| **V2** | Static few-shot LLM | add 2–3 fixed example pairs to every prompt | **Does few-shot help at all?** |
| **V3** | RAG few-shot, text-only KB | retrieve CWE descriptions dynamically per query | **Does retrieval beat static few-shot?** |
| **V4** | RAG few-shot, text + code KB | add MITRE Demonstrative Examples + Semgrep rule code chunks | **Do code examples in the KB help?** |
| **V5** | V4 + hybrid retrieval (semantic + BM25) | add BM25 keyword search fused via RRF | Does hybrid retrieval beat semantic-only? |
| **V6** | V5 + graph expansion (1-hop) | add CWE graph neighbors to the candidate set | **Does the graph add signal?** (examiner's B2 vs B3) |
| **V7** | Full multi-agent (V6 + ValidatorAgent) | add rule-based evidence-grounding validator | Does multi-agent verification reduce FPs? |
| **V8** | V7 without ValidatorAgent | remove validator | Isolates the ValidatorAgent's contribution |

**Baseline commitment (updated 2026-11-28):** every V1–V8 variant **always calls the LLM on every input** — no skip-LLM fast-path in the primary ladder. Security's FN cost dominates FP cost (MultiVer, 2026), so skipping the LLM on static-signal agreement introduces unacceptable high-confidence false negatives on business-logic flows the static layer can't model. Cost-awareness contribution moved to §3.X below (cross-cutting routing ablation).

### Expected results table shape

| Variant | Juliet F1 | Juliet P / R | OWASP F1 | Real-CVE F1 | Tokens/call | Latency (s) | Notes |
|---|---|---|---|---|---|---|---|
| V0 | | | | | 0 | | rule-only |
| V1 | | | | | | | |
| … | | | | | | | |

Also report **per-CWE breakdown** (15 pairs per CWE on Juliet → ±25 point CI per CWE — don't over-interpret small per-CWE deltas) and **per-pair-type breakdown** (G2B / B2G / plain, because G2B safe units are constant-source and can be passed by spotting constants).

### Delta interpretation rubric

| ΔF1 (relative to previous V) | What it means |
|---|---|
| ≥ +5 pts | Component earns its token/latency cost. Keep. |
| 0 to +5 pts | Marginal. Report honestly; may or may not be worth it. |
| ≈ 0 | No contribution. Honest thesis says so. |
| < 0 | Component actively hurts. Interesting finding — report why. |

### Cross-cutting ablations (orthogonal to the V ladder)

Run these once V6 is working:

1. **KB size ablation** — same V6 pipeline, but swap KB between L1 (60 CWEs), L2 (200), L3 (700). Measures coverage/precision tradeoff.
2. **Unseen-CWE generalization** — hold out 4 of the 9 CWE families. Tune on the other 5. Report dev vs held-out families separately. Addresses examiner's §1.2.
3. **Pair-type breakdown** — always report G2B / B2G / plain separately, never aggregated only.
4. **SAST baselines (free)** — run Semgrep OWASP Java pack + SpotBugs/Find Security Bugs + CodeQL on the **full 7,853-pool**, not just the 345. Zero LLM cost. Addresses examiner's §1.3.
5. **Model-tier routing** (NEW, see §3.X) — same V7 pipeline, two routing modes:
   - R_all_hosted: all inputs → Groq (headline F1 numbers come from this mode)
   - R_tiered: route by signal strength → Ollama local for low-signal cases, Groq for high-signal and ambiguous cases
   Measures whether the cheap local LLM costs recall. Every input still gets LLM scrutiny at some tier.
6. **Confidence-tiered output** (NEW, see §3.Y) — same V7 pipeline, output format differs:
   - Flat verdict (one label per input, headline F1 computed this way)
   - Tiered output A/B/C by cross-agent agreement (A = auto-report, B = human review, C = low confidence)
   Measures whether cross-agent agreement is a useful triage signal for human reviewers.

### Design-locked reference: `docs/DESIGN_LOCKED.md`

**2026-12-01**: the chosen pipeline and future-work scope are locked in `docs/DESIGN_LOCKED.md`. Any agent proposing "next steps" or questioning the pipeline should check that file first — it's the single source of truth for what the seminar presents vs what is explicitly future work.

### §3.X — Model-tier routing (replaces the fast-path idea)

**Rule:** always call an LLM. Route between tiers based on signal strength from EvidenceAgent + KnowledgeAgent.

| Rule-risk | Retrieval confidence | Coverage | LLM tier | Why |
|---|---|---|---|---|
| Low (≤0.15) | Low (≤0.30) | n/a | **Ollama local (Llama-3.1-8B)** | Static signals are quiet; cheap local LLM is enough to confirm "safe" |
| Any flag, conflict, mid-range, or high-signal agreement | — | — | **Groq hosted (Llama-3.3-70B)** | Suspicious or ambiguous cases get the stronger model |

**Why this is safer than skip-LLM:**
- No FN from routing alone — every input still gets an LLM looking at it
- Static-blind cases (business logic, cross-method taint) still reach Groq if ANY signal fires
- Static-silent SAFE cases (true negatives) are handled by Ollama cheaply
- Each tier's recall is measured separately

**Routing metrics to report:**
- % of inputs routed to local vs hosted
- Recall on local-tier cases (critical — this is where FN would hide)
- Recall uplift from Groq vs Ollama on identical inputs (upper-bound on cost savings)
- Per-tier F1, dollar cost per unit, tokens/day consumed

**Related work precedent:** HeterogenousMAS (Wang, AAMAS 2026) uses the same two-tier pattern (DeepSeek-V3 cloud + Qwen3-8B local). Our contribution is composing it with RAG + CWE graph — which they do not have.

### §3.Y — Confidence-tiered output

Every input runs the full pipeline; the **output format** is tiered by cross-agent agreement:

| Tier | Condition | Action |
|---|---|---|
| **A — auto-report** | EvidenceAgent flagged spans AND KnowledgeAgent returned the same CWE AND LLM verdict matches AND ValidatorAgent grounding passes | Emit finding with high confidence |
| **B — human review** | Any two agents disagree (e.g., LLM says vulnerable but ValidatorAgent fails grounding) | Flag for review; include which agents disagreed and why |
| **C — low confidence** | LLM uncertain (explicit low-confidence field) or ValidatorAgent fails on cited-line check | Emit "possibly vulnerable, low confidence" — do not auto-report |

**Metrics to report:**
- Distribution over tiers (what % of inputs land in A/B/C)
- F1 of Tier-A findings vs Tier-B + Tier-C
- Human review effort saved (% of inputs not needing manual review = Tier A size)

### Metrics (per variant, per dataset)

- **Detection:** precision, recall, F1, specificity, false-positive rate, confusion matrix
- **CWE classification:** top-1 accuracy, hierarchical accuracy (correct family even if wrong leaf)
- **Retrieval only (V3+):** Recall@1 / @3 / @5, MRR
- **Explanation quality:** evidence-line localization P/R/F1, unsupported-claim rate
- **Efficiency:** median + p95 latency, tokens/call, failure rate, cost per unit
- **Routing (NEW):** % local-tier / hosted-tier, per-tier recall, Groq-vs-Ollama uplift on matched subset
- **Tiering (NEW):** distribution over A/B/C, F1 per tier, review-effort saved

### Token budget

| Scope | Tokens | Days on free Groq (200k/day) |
|---|---|---|
| Full V0–V8 ladder, all inputs on Groq | ~11 M | ~55 days |
| Full V0–V8 ladder with model-tier routing (assume 40% local) | ~6.6 M | ~33 days |
| Headline subset V0, V2, V4, V6, V7 with routing | ~3.6 M | ~18 days |
| V1–V5 on Ollama entirely for development | 0 hosted | runs on laptop |

**Strategy:** V1–V5 development on local Ollama only, V6–V8 evaluation with model-tier routing (R_tiered is the normal deployment mode). R_all_hosted runs only as a cross-cutting ablation to measure the recall cost of local-tier routing.

---

## 4. Open design decisions

Still to resolve before the full ladder runs:

- [ ] **KB content layer** — ship L1 or L2 for the headline? (Current lean: start MVP at L1, expand to L2 before headline runs.)
- [ ] **Code examples in KB** — L1/L2 with or without MITRE Demonstrative Examples + Semgrep rule code? **Decision deferred to V3 vs V4 result.**
- [ ] **Few-shot example count** — 2, 3, or 5 retrieved examples per prompt? (Token cost scales linearly.)
- [ ] **Juliet loader closure fix** — `src/cwe_vuln/dataset/juliet.py` still extracts entry method only. Must switch to recorded closures (40% of vulnerable units need helpers) before any run on the new split. **Blocker for V1+.**
- [ ] ~~**Cost-aware fast-path threshold formula**~~ — **DROPPED 2026-11-28.** Skip-LLM fast-path removed from the primary pipeline due to FN risk. Replaced by model-tier routing (§3.X) and confidence-tiered output (§3.Y) — both preserve "always call LLM."
- [ ] **Model-tier routing signal thresholds** — exact cutoffs for routing to Ollama vs Groq. Calibrate on dev (138 Juliet dev pairs) by measuring Ollama recall at each cutoff.
- [ ] **Tier-A agreement rule** — exact conditions for all-agents-agree. Baseline: EvidenceAgent spans overlap LLM-cited lines AND KnowledgeAgent top-1 CWE == LLM CWE AND ValidatorAgent passes. Tune during V7 development.
- [ ] **Sanitizer coverage** — CWE ids inside string literals now replaced, but spot-check for leaked labels across OWASP and real-CVE loaders before V1 runs.

---

## 5. Immediate task list

| Priority | Task | Blocker for |
|---|---|---|
| ✅ P0 | ~~Fix Juliet loader to use closure line ranges from split files~~ — **done 2026-11-29** via `load_pairs_from_split` + `SplitPair` in `src/cwe_vuln/dataset/juliet.py`; 145/145 pytest pass | V1+ unblocked |
| ✅ P0 | ~~Build L1 KB (60 CWEs from MITRE XML + Semgrep rules), FAISS index, BM25 index~~ — **done 2026-11-29**. 57 entries in `data/cwe/knowledge.json` from MITRE catalog 5.0 (schema cwe-8 auto-detected), 34 primary seeds + 27 1-hop neighbors. Semgrep rule chunks deferred to V5+. 4 NVD-category CWEs (19/254/264/310) can't be included — not MITRE Weakness entries. Baseline retrieval on 138 dev pairs: R@1=44.9%, R@3=68.8%, R@5=73.9%, Hierarchical R@5=80.4%. | V3+ unblocked |
| ✅ P1 | ~~Implement V0 rule-only runner against the new split; record baseline F1~~ — **done 2026-11-29** via `scripts/run_v0_baseline.py`. Juliet test F1=0.265 (P=0.671, R=0.165, Spec=0.919). Dev F1=0.266 — within 0.01 of test across every metric. Per pair type: plain F1=0.732 (regex handles crypto/credentials well), G2B F1=0.156 (regex can't tell tainted source from constant), B2G F1=0.250 (regex can't see the sanitizer). CWE top-1 conditional accuracy 52.6%. Results at `results/thesis/v0_rule_only_juliet_{dev,test}.json`. | Baseline for V1+ deltas |
| ✅ P1 | ~~Implement V1 zero-shot on local Ollama~~ — **done 2026-11-29** via `scripts/run_v1_zeroshot.py` on Ollama `llama3.1`. Juliet test F1=0.666 (+0.401 vs V0), R=0.910, Spec=0.177. Per pair type: G2B 0.689 (+0.533), B2G 0.667 (+0.417), plain 0.462 (−0.270 vs V0 — regression on literal-pattern bugs). Dev F1=0.665 — within 0.001 of test. Parse errors 2.0%. Results at `results/thesis/v1_zeroshot_juliet_{dev,test}.json`. | V2 vs V1 delta ready |
| ✅ P1 | ~~Implement V2 static few-shot + V3 RAG + V7 full-pipeline + V3a dynamic few-shot on llama3.1:8b~~ — **done 2026-11-30** via scripts/run_v{2,3,7,3a}_*.py on a stratified 46-pair dev sample. Ladder F1: V0 0.246, V1 0.672, V2 0.450, V3 0.650, V7 0.650, **V3a 0.698 (new best)**. Findings: (a) V2 regressed on plain-pair F1 to 0.000 — naive static few-shot over-anchored llama3.1-8b, (b) V3 recovers with better specificity, (c) V7's rule-based validator was a no-op (0 downgrades) on 8B, (d) **V3a — retrieval-matched dynamic few-shot — is the new best: plain F1 0.909 vs V2's 0.000 (+90.9pt gap), overall F1 0.698 vs V1's 0.672. Example SELECTION dominates example COUNT.** Four defensible thesis findings. Results at `results/thesis/ladder_llama31-8b_strat46/`. | V3a is the winning combo on local 8B |
| P1 | Overnight: re-run V1-V7 ladder on DeepSeek-R1:14b or hosted Groq with full dev | Cross-model generalization |
| P2 | Fix few-shot example selection — V2 regression suggests examples need to cover plain pairs (crypto, credentials) | V2 improvement |
| P1 | Wire ChatProvider dispatcher: single `reason(prompt, tier)` interface routing to Ollama or Groq | Routing ablation |
| P1 | Implement routing signal calculator + threshold calibration on dev | §3.X routing ablation |
| P2 | Implement confidence tier labeller (A/B/C based on cross-agent agreement) | §3.Y tiering ablation |
| P2 | Add Semgrep + SpotBugs SAST baselines on full 7,853 pool | Examiner §1.3 |
| P2 | Design unseen-CWE evaluation split (which 4 of 9 families to hold out) | Examiner §1.2 |
| P3 | Build code-aware embedder path for V4 | V4 |
| P3 | Build ValidatorAgent grounding checks (cited lines exist, CWE in KB, span overlap) | V7 |

---

## 6. What this plan addresses in the examiner's review

| `Richa.docx` concern | Addressed by |
|---|---|
| §1.1 Dataset size (12 units → insufficient) | §1 of this file: 1,266 test units, 23 CWEs, provenance recorded |
| §1.2 Unseen-CWE evaluation redesign | §3 cross-cutting ablation #2 |
| §1.3 Baseline effectiveness not demonstrated | V0 baseline + SAST baselines on full pool |
| §4 Novelty not established | §8 below: six-point novelty claim with per-paper gap analysis |
| §5.2 B0–B5 ablation ladder | Mapped 1:1 to V0 (B0), V1 (B1), V3 (B2), V6 (B3), V7 (B4), V8 (B5) |
| §5.3 Metrics (per-CWE, confidence intervals) | §3 metrics section, per-CWE + per-pair-type + per-tier breakdown |
| §6 Near-duplicate code across splits | Already enforced by `check_splits.py` J10 |
| FN risk from static-only fast-path | §3 baseline commitment + §3.X routing: every input always gets an LLM |

---

## 7. References inside the project

| Doc | Path |
|---|---|
| Dataset source of truth | `/Users/richavrm/Downloads/rag_research/docs/dataset.md` |
| Project conventions | `/Users/richavrm/Downloads/rag_research/AGENTS.md` |
| Approach doc | `/Users/richavrm/Downloads/rag_research/docs/design/` (pending) |
| Examiner review | `/Users/richavrm/.kiro/crew/uploads/f9ad8746c936453283cc539a5c0249e1_Richa.docx` |
| Thesis explainer PDFs | `/Users/richavrm/Downloads/rag_research/02_RAG-MultiAgent-CWE-Vuln_Explained.pdf`, `/Users/richavrm/Downloads/rag_research/03_Dataset_and_Split.pdf` |
| Reference research papers | [github.com/richa-code01/rag-multiagent-cwe-vuln/tree/main/ResearchPapers](https://github.com/richa-code01/rag-multiagent-cwe-vuln/tree/main/ResearchPapers) — HeterogenousMAS, MARVEL, MulVul, MultiVer, RP1 |

---

## 8. Multi-agent design & novelty

### Architecture — 4 agents + orchestrator

Every input flows through four specialized agents, only one of which calls an LLM. The orchestrator wires them, routes the LLM call, and labels the confidence tier.

| Agent | LLM? | Inputs | Produces | Ablation when removed |
|---|---|---|---|---|
| **1. EvidenceAgent** | No (regex + AST) | Sanitised Java unit | Suspicious spans, source/sink hints, candidate CWE families, rule-risk score | → System has no static grounding; ReasoningAgent must infer everything from code alone (V1) |
| **2. KnowledgeAgent** | No (hybrid RAG + graph) | Code summary, candidate CWE families from Agent 1 | Top-5 CWE chunks (semantic + BM25 + 1-hop graph), retrieval confidence, coverage estimate | → System is V1 zero-shot LLM (no retrieval) |
| **3. ReasoningAgent** | **Yes** — routed Ollama or Groq | Code + evidence spans + retrieved CWE chunks | Structured finding: `{cwe_id, lines, root_cause, fix, confidence}` | → System reduces to V0 rule-only baseline |
| **4. ValidatorAgent** | No (rule-based) | Finding from Agent 3 + code + KB | Pass/fail per check: schema valid, cited lines exist, CWE in KB, spans overlap EvidenceAgent spans | → System is V8 (full minus validator) |

Plus **CostAwareOrchestrator** (pipeline driver): routes ReasoningAgent to Ollama or Groq (§3.X), then labels the output into tier A/B/C (§3.Y). Not itself an agent.

### Novelty — what no prior paper has composed

Based on reading HeterogenousMAS, MARVEL, MulVul, MultiVer, RP1 (see `/Users/richavrm/Downloads/rag_research/ResearchPapers/` or the GitHub link in §7):

| Capability | HeterogenousMAS | MARVEL | MulVul | MultiVer | RP1 | **This thesis** |
|---|---|---|---|---|---|---|
| RAG (semantic retrieval) | ✗ | ✗ | ✓ | ✗ | ✓ | ✓ |
| **CWE knowledge graph (1-hop expansion)** | ✗ | ✗ | ✗ | ✗ | ✗ | **✓** |
| **Model-tier routing with always-LLM** | partial (same role, different model) | ✗ | ✗ | ✗ | ✗ | **✓** |
| **Rule-based grounding validator (not LLM-critic)** | ✗ (LLM verifier) | ✗ | ✗ | ✗ | ✗ (LLM validator) | **✓** |
| **CWE-family-disjoint generalization** | ✗ | ✗ | ✗ | ✗ | ✗ | **✓** |
| **Dual-tier eval (synthetic + real CVEs)** | ✗ (Juliet only) | ✗ (RTL) | ✗ (PrimeVul only) | ✗ (Python only) | ✗ (Big-Vul only) | **✓** |
| **Confidence-tiered output for triage** | ✗ | ✗ | ✗ | ✗ | ✗ | **✓** |

Seven differentiators, three of which no prior paper does at all (CWE graph, cross-agent-agreement tiering, CWE-family-disjoint eval).

### Novelty paragraph (draft for thesis abstract)

*"We propose a 4-agent RAG framework for explainable Java vulnerability detection that composes five contributions not previously combined in prior work: (i) hybrid retrieval over MITRE CWE text fused with 1-hop graph expansion over the CWE relationship taxonomy, (ii) cost-aware model-tier routing between local and hosted LLMs that allocates stronger reasoning to high-signal cases while every input receives LLM scrutiny at some tier, (iii) a non-LLM evidence-grounding validator that verifies cited-line existence rather than relying on LLM self-critique, (iv) confidence-tiered finding output based on cross-agent agreement, routing high-confidence findings to automated reporting and low-confidence findings to human triage, and (v) CWE-family-disjoint generalization evaluation on a dual-tier benchmark spanning synthetic paired code (Juliet, 23 CWEs; OWASP Benchmark) and real-world CVEs (CWE-Bench-Java + Vul4J). We show through controlled ablation (V0 through V8 plus two cross-cutting routing and tiering studies) that each component contributes measurable detection gains without introducing high-confidence false negatives, which is the critical failure mode in security applications."*

---

## 9. Prior art notes (what we borrow, what we drop)

| Paper | What we borrow | What we drop | Where cited |
|---|---|---|---|
| **HeterogenousMAS** (Wang, AAMAS 2026) | Two-tier local+cloud model routing; verifier-after-reasoner pattern | Game-theoretic formalism (not needed for M.Tech thesis page budget); fixed 3-expert pool (we have one ReasoningAgent, not three) | §3.X routing; §8 novelty table |
| **MARVEL** (Collini et al., NYU 2026) | Supervisor-executor pattern as future-work scalability note; tool-use design per agent | 7-agent setup (overkill for 23 software CWEs); hardware RTL focus | §8 as "scalability direction" |
| **MulVul** (Wu et al., 2026) | Coarse-to-fine routing idea — EvidenceAgent predicts family, KnowledgeAgent graph-expands within family; retrieval tool on multiple agents | Per-CWE-category detector agents (1 ReasoningAgent suffices for 23 CWEs); Cross-Model Prompt Evolution (defer to future work) | §3.X; future work |
| **MultiVer** (Rajan, ICML 2026) | Ablation methodology — isolate each agent's incremental contribution in pp; FN > FP asymmetry framing; recall-focused design for security | Union voting across 4 LLM calls (precision tanks; ValidatorAgent gets precision back without 4× LLM cost) | §3 baseline commitment; §8 novelty |
| **RP1** (Saju et al., Ontario Tech 2026) | Detector→Validator baseline comparison as a direct comparison point | Only 5 CWEs; did not combine RAG with dual-agent (this thesis does) | §8 as baseline comparison |

Full paper summaries available on request — raw PDFs at the GitHub ResearchPapers folder referenced in §7.

---

*Edit this file as decisions get made. Every row above can move; the ladder is the contract.*
