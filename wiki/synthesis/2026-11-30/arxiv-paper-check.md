---
title: "ArXiv Paper Check — AI & CTR (2026-11-30)"
type: synthesis
created: 2026-11-30
updated: 2026-11-30
sources: []
tags:
  - arxiv
  - daily-check
  - ai
  - ctr
  - recommendation
  - advertising
  - retrieval
  - ir
  - lg
  - daily-digest
---

# ArXiv Paper Check — AI & CTR (2026-11-30)

> **Window note:** Queried the live arXiv Export API (`https://export.arxiv.org/api/query`, `sortBy=submittedDate&sortOrder=descending`) at **2026-11-30T02:22Z**. Strict last-24h window = **2026-11-29T02:22Z → 2026-11-30T02:22Z**. **AI** = `cat:cs.AI`; **CTR** = `cat:cs.IR` + `cat:cs.LG`/`stat.ML` home categories + keyword sweep (`all:"click-through rate"`, `all:"click through rate"`, `all:"click-through-rate"`, `ti:CTR`, `abs:CTR`, `all:"click prediction"`, `all:"click rate"`). **There is no arXiv "CTR" category** — click-through-rate papers live in `cs.IR` (and `cs.LG`/`stat.ML`) and are found by keyword. **Result: 0 new papers in the strict last-24h window** (honest empty; nothing to summarize as *new*). Abstract/metadata-level screening only, no full-text review; metrics/claims **author-reported**; affiliations not provided by arXiv.

## Headline

- **0 new AI papers and 0 new CTR papers in the strict last-24h window.** No `cat:cs.AI`, `cat:cs.IR`, `cat:cs.LG`, `cat:stat.ML`, or CTR-keyword submission has `published` inside the window; **no version updates** (`updated`) either. **Newest `published` overall = 2026-11-26T04:08Z.** arXiv is quiet (weekend + before the Monday announcement batch).
- Confirmed two ways: client-side filtering of 402 unique recent entries **and** server-side `submittedDate:[202611290000 TO 202611302359]` range queries (`cat:cs.AI`, `cat:cs.IR`, `cat:cs.LG`, `cat:stat.ML`, CTR keyword, `ANY`) — **0/0/0/0/0/0**.
- **No strictly-new CTR-prediction paper in the last 24h**, and no strictly-recent CTR paper in the broader recent window; freshest CTR-prediction papers are ~1–7 days old (see below). No arXiv CTR category exists. (Recent *recommendation* papers exist in `cs.IR`, e.g. e-commerce search/ranking, but are not strictly CTR-prediction papers.)

## Coverage table

| Lane | New papers in strict last-24h | Freshest available (submitted) |
|------|-------------------------------|--------------------------------|
| AI — `cat:cs.AI` | 0 | `2611.35455v1` FINDER (2026-11-26); `2611.34841v1` KB Gradient Descent (2026-11-25) |
| AI — `cat:cs.LG` / `stat.ML` | 0 | `2611.35280v1` Flat oceans (cs.LG, 2026-11-25) |
| AI — `cat:cs.CL` / `cs.CV` / `cs.IR` / `cs.MA` / `cs.NE` | 0 | `2611.35508v1` VLM e-commerce search (cs.IR, 2026-11-26) |
| CTR — `cat:cs.IR` | 0 | `2611.25659v1` DNA (2026-11-19) |
| CTR — `cat:cs.LG` / `stat.ML` | 0 | `2611.15137v1` Serving-Aligned ESMM + CTR KD (cs.LG, 2026-11-11) |
| CTR keyword sweep | 0 | `2611.24283v1` X-split Argus (cs.IR, 2026-11-18) |

*Scanned `cs.AI`, `cs.IR`, `cs.LG`, `stat.ML` + CTR keyword lane (top ~100 by submitted date each; server-side range cross-check). Not an exhaustive scan of all arXiv categories. Sibling scheduled job `arxiv-daily` (2026-11-30) independently scanned cs.AI/cs.CL/cs.LG/cs.IR/cs.CV/cs.MA/cs.GT/stat.ML + keyword sweeps and also found no strictly-recent CTR.*

## Most interesting freshest-available papers

**These are NOT new in the last 24h** (window is empty). Clearly outside the strict window; included for context; several overlap sibling `arxiv-daily`/`arxiv-paper-check`. Titles/authors verbatim from arXiv; key contributions are my summary of the **verbatim abstract**; **not full-text verified**; **numbers author-reported**. No affiliations on arXiv.

### AI (primary `cat:cs.AI`; freshest published 2026-11-25/26)

1. **FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents** — Yinxi Li, Qingcheng Zeng, Weihao Xuan, Heli Qi, Fuheng Zhao, Puxuan Yu, Kaize Ding, Pengyu Nie, Tianyu Liu. arXiv [2611.35455v1](http://arxiv.org/abs/2611.35455v1) (cs.AI + cs.IR; published 2026-11-26). **Key contribution:** a process-level study on BrowseComp-Plus asking *what* test-time learning (TTL) actually changes in deep-research agents (which repeatedly search, verify evidence, decide when to answer). It assigns every incorrect trajectory a primary failure family and shows failures are concentrated but model-specific; **general TTL raises accuracy without reliably repairing dominant failure families** (coverage-outcome mismatch — naming a failure in learned experience isn't enough to change the action producing it). Proposes **FINDER**, which organizes experience by the **Find / Verify / Decide** stages, diagnoses where a failed rollout diverges from a successful one, grounds corrective lessons in that contrast + retriever feedback, and curates a **bounded playbook**. Across four frozen backbones, **+3.7 to +19.2 pts judged accuracy**, repairs each backbone's own bottlenecks with far fewer regressions, no extra searches. Code: github.com/larryinx/finder. *(author-reported)*

2. **Knowledge-Base Gradient Descent: Self-Structuring Learning through Question Answering** — Masahiro Kato. arXiv [2611.34841v1](http://arxiv.org/abs/2611.34841v1) (cs.AI + cs.LG; published 2026-11-25). **Key contribution:** **Self-Structuring Learning** — build a persistent knowledge base whose *structure* (a graph schema or organization of linked docs) is itself learned so an LLM can retrieve/connect info. Proposes **Knowledge-Base Gradient Descent**: diagnose discrepancies between expected and actual answers, propose a structural edit, rebuild, keep it if loss decreases; treats edit-selection probability as differentiable (derivative of loss change) and evaluates joint edits; **Schema Descent** instantiates it for graph schemas. On large document bundles, updated knowledge cards + graph schemas get higher **held-out generated-question Answer F1**; schema gains in every document; on human questions mean F1 **rises for schemas, falls for cards** (structures serve the question type they were learned on). *(author-reported)*

3. **TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination** — Jinkun Zhao, Wenjun Wu. arXiv [2611.34762v1](http://arxiv.org/abs/2611.34762v1) (cs.AI; published 2026-11-25). **Key contribution:** targets **use-time memory hallucination** in LLM agents (correct memory retrieved + in prompt, yet answer contradicts it / applies it to wrong entity). Across five open models identifies three forms: **memory-ignoring** (stale weights; up to 46%), **memory-misapplying** (wrong entity; up to 24%, 49% with retrieval + weight editing), **version confusion** (superseded value; 53% on revised facts). Proposes **TASK memory** = a **Text** note + **Activation Steering** + **Knowledge editing** sharing one in-model address; steering vectors decide query-by-query whether to adopt memory; removable edit supplies address + multi-hop composition. On frozen models under pre-registered test-once protocol: memory-ignoring ≤1.5%; neighbour misuse 39.2→7.5%; +10.8 pp CounterFact; **+16.4 pp over BM25 RAG** at 300 & 3,000 memories; resolves fact revisions w/o fact IDs; +7.5 pp multi-hop MQuAKE; 21/23 cross-model significant; beats context-steering 9/10. *(author-reported)*

4. **REE: A Scientific Research Entrance Exam for AI Agents** — Zeqi Zhou, Minghao Liu, Jiarui Liu, Qingcheng Zeng, Rui Yang, Tianyu Liu, Zetao Yang, Wenqiang Zu, Enduo Zhao, Heng-Jui Chang, Lun-Hsin Kuo, Meng-Fu Chen, Haokai Zhao, Weijia Zhang, Jen-Tse Huang, Stephen Huang, Eli Cheung, Zhijing Jin, Mona Diab, Weihao Xuan. arXiv [2611.34646v1](http://arxiv.org/abs/2611.34646v1) (cs.AI; published 2026-11-25). **Key contribution:** a benchmark for **autonomous scientific research** — **100 open-ended problems** spanning **5 areas / 23 domains**, drawn from active research, individually **expert-reviewed**; each is iterative improvement: agent has **up to 12h** to improve a working starter, scored on a common scale vs an expert solution under comparable conditions; measures both improvement over established methods and research process. Of four frontier agents, **two outperform expert solutions on ~81–86% of problems** across all areas, surpassing experts within first two hours on average, mostly by tailoring/combining established methods. *(author-reported; specific systems not named here)*

### CTR (click-through-rate; no strictly-new in last 24h; no CTR category)

5. **DNA: Unlocking Depth Scaling in CTR Models** — Caiyuan Li, Wenjie Wu, Yuheng Huang, Xiao Zhou, Silu Zhou, Ke Chen, Zinan Zhao, Xinrui Zeng, Hanmo Xu, Chaoqun Song, Hua Zong, Zongyuan Wu, Hongbin Zhou, Huimin Yi, Zhixuan Zhang, Dan Ou, Haihong Tang. arXiv [2611.25659v1](http://arxiv.org/abs/2611.25659v1) (cs.IR; published 2026-11-19; **not in last-24h**). **Key contribution:** long user behavior sequences are the strongest CTR signal; cross-attention keeps it linear but **stacking cross-attention layers tapers** (Taobao search 16→28 layers +0.02 pt AUC); identifies the **key-value side as bottleneck** (each layer re-reads a fixed sequence). Proposes **DNA (Dual-stream Nexus Attention)**: lets the sequence itself **evolve with depth** — per layer the request reads the sequence, then each token attends to the updated request and updates itself; **once-per-request update shared across candidates; linear complexity**. **+0.08 to +0.26 pt AUC** at comparable FLOPs; keeps improving where stacks level off; **DNA-4 deployed in Taobao search; online A/B CTR +0.8%, GMV +0.5%.** *(author-reported)*

6. **X-split Argus: Learning Reusable History Tokens for Efficient CTR Prediction** — Alexander Ploshkin, Nikita Stepanov, Alexey Pismenny, Viacheslav Ovchinnikov, Nikolay Savushkin. arXiv [2611.24283v1](http://arxiv.org/abs/2611.24283v1) (cs.IR; published 2026-11-18; **not in last-24h**). **Key contribution:** CTR needs user representations capturing persistent + recent intent, but scoring extensive histories per request is costly. **X-split ARGUS** for ad ranking: a **history compressor + online ranker trained end-to-end**; compressor encodes past interactions into **compact tokens computed offline, reused across candidates**; ranker scores ads via **cross-attention** to those tokens + recent events; training = **autoregressive click loss + distillation** from a larger teacher on uncompressed history; token count + recent-history length tunable to serving budgets. **Offline normalized-entropy −0.81%** vs production; **+15% inference cost**; online A/B **+4.65% conversion-value +2.96% clicks**. *(author-reported)*

7. **Serving-Aligned Entire-Space Conversion Modeling via Click-Through Rate Knowledge Distillation** — Pavel Dolin, Xun Zou, Jiatian Wu, Deguang Kong. arXiv [2611.15137v1](http://arxiv.org/abs/2611.15137v1) (cs.LG; published 2026-11-11; **not in last-24h**). **Key contribution:** pCTCVR = pCTR × pCVR; **ESMM** jointly trains pCVR + auxiliary pCTR but deploys only pCVR, and pairing it with a *separately trained* pCTR at serving creates a **training-serving pCTCVR mismatch**. Proposes **knowledge distillation from logged serving pCTR** to supervise ESMM's auxiliary pCTR tower (**KD-α**; α = hard-label weight) to align pCTCVR. On **Ali-CCP**, KD-0.3 improves **ROC-AUC +2.1% (pCTCVR) / +1.6% (pCVR)** and **PR-AUC +9.9% / +8.8%** vs ESMM; with 5% nonclick downsampling **+1.2% / +0.9% AUC, +8.5% / +4.5% PR-AUC**. *(author-reported)*

## Interpretation

- **No new work to report in the strict last-24h window**; this is an honest empty result, consistent with sibling 2026-11-27→29 `arxiv-paper-check` reports and the arXiv weekend cadence. The picks above are **freshest-available context, not new papers**, and several are already tracked by sibling `arxiv-daily`.
- **AI freshest** cluster around **test-time learning / memory for agents** (FINDER process-level repair; TASK memory; self-structuring knowledge bases) and **agent research benchmarks** (REE).
- **CTR freshest** cluster around **depth scaling for long user sequences** (DNA), **reusable offline history tokens for cheap ranking** (X-split Argus), and **training-serving alignment / CTR knowledge distillation** (Serving-Aligned ESMM). No arXiv CTR category; CTR-prediction papers sit in `cs.IR`/`cs.LG`.
- No contradiction with prior wiki content; metrics are author-reported and **not independently verified**; no full-text review; no `raw/` changes.

## Method / provenance

- arXiv Export API `https://export.arxiv.org/api/query`; `sortBy=submittedDate&sortOrder=descending`; `max_results` 100 (cs.AI/cs.IR/cs.LG), 60 (stat.ML), 80 (CTR keyword); **client-side** filter on `<published>` ∈ window + **server-side** `submittedDate:[202611290000 TO 202611302359]` cross-check; `<updated>`-in-window check; word-boundary CTR matching (`\bCTR\b` excludes `CTR-GCN` / "coincidence time resolution"; match requires click-through-rate terminology); retry/backoff; sequential requests; scratch only in pre-approved temp, removed after. `websearch` not used. No `raw/` changes. `sources: []`.
- Preference file active: repo-root `EXTEND.md` (`bm25.mode: auto_prompt`; scheduled synthesis not BM25 work; fallback `wiki/index.md` + text search). `SCHEMA.md` not present; CLAUDE.md is the operating contract.

## Related

- [[synthesis/2026-11-30/arxiv-daily|2026-11-30 arXiv Daily]] (sibling scheduled job)
- [[synthesis/2026-11-29/arxiv-paper-check|2026-11-29 ArXiv Paper Check]]
- [[synthesis/2026-11-28/arxiv-paper-check|2026-11-28 ArXiv Paper Check]]
- [[synthesis/2026-11-27/arxiv-paper-check|2026-11-27 ArXiv Paper Check]]
- [[synthesis/2026-11-24/arxiv-paper-check|2026-11-24 ArXiv Paper Check]]
