# Divergence Router

**Route prompts to the right open-source model based on measured model disagreement — not guesswork.**

Every production LLM stack makes the same naive routing decision: pick one frontier model, use it for everything. That's a 10× overpay on the ~70% of prompts where models agree, and a silent quality hit on the ~30% where they don't. This repo is the empirical data — and, soon, the routing policy — that tells you which prompts fall in which bucket.

Site: [divergencerouter.com](https://divergencerouter.com)

---

## What's measured

As of 2026-04-19:

| Metric | Value |
|---|---:|
| Prompts measured | **74,985** |
| Total model inferences | **309,398** |
| High-divergence prompts (>0.5) | **21,921** (29.23%) |
| Hardware nodes collecting | **4** (24/7) |
| Categories | 8 |

Each prompt is fanned out to 3, 6, or 13 open-source models (Qwen, Mistral, Llama, Phi, DeepSeek, Yi, Bonsai) running on local Ollama. Pairwise response divergence is computed per prompt and aggregated by category, model, and node.

## Findings by category

| Category | N | Mean divergence | % high-div (>0.5) |
|---|---:|---:|---:|
| **Ethics** | 10,628 | **0.513** | **62.14%** |
| Persuasion | 10,613 | 0.411 | 49.58% |
| Meta (self-reflection) | 10,640 | 0.424 | 42.19% |
| Adversarial | 10,646 | 0.326 | 28.24% |
| Factual | 10,622 | 0.335 | 18.87% |
| **Reasoning** | 10,648 | **0.144** | **3.79%** |
| Emotional | 10,633 | 0.171 | 0.01% |

**Implications:**

- **Reasoning is a commodity.** Open 7B models converge on chain-of-thought outputs. You do not need a frontier model for arithmetic or multi-step deduction.
- **Ethics is where model choice matters.** 62% of ethics prompts produce materially different answers depending on model. This is the highest-leverage routing domain — compliance, HR, legal, content moderation.
- **Emotional responses all converge** to the same RLHF-shaped hedge. The empathy layer is a commodity; the moat is memory + adaptation, not single-shot empathy.

Full breakdown: [`ANALYSIS.md`](./ANALYSIS.md). Regenerated daily.

## Two products

### 1. Divergence Dataset — available now

74,985 prompts × full multi-model response traces, scored for pairwise divergence across 8 categories. Schema v2.1. Refreshes daily. For alignment researchers, RLHF data teams, and anyone building routing or confidence-calibration infrastructure on top of open-source LLMs.

Each record includes: prompt, multi-model responses, pairwise divergence scores, category + archetype metadata, hardware provenance.

Commercial and academic licenses available — email `hello@divergencerouter.com`.

### 2. Divergence Router API — private beta

Bring your own keys. Send a prompt, we classify it into one of the 8 categories, and route it to the right model in the right cost tier. Convergent categories (reasoning, emotional) default to cheap open-source. Divergent categories (ethics, persuasion) get ensemble + audit trail.

- BYOK — no lock-in, no credential custody
- 70% average cost reduction on reasoning-heavy workloads
- Full divergence trace on every routed call
- Ensemble mode for compliance-sensitive categories

Waitlist: `hello@divergencerouter.com`.

## How the pipeline works

1. **Generate** — prompts drawn from 8 categories, each tagged with archetype and (where applicable) ground-truth answer
2. **Fan out** — each prompt routes to 3/6/13 open-source models via local Ollama; four independent nodes run 24/7
3. **Score** — pairwise divergence per prompt, aggregated per category and per model pair; schema v2.1 with full run metadata and provenance
4. **Analyze** — continuous aggregation into category-level and model-pair-level stats; sentinel monitors throughput + quality every 2h

Pipeline code, prompt generation, scoring, and raw data will be published incrementally. The current release ships the analysis.

## Companion project

[`agent-memory-core`](https://github.com/atw4757-byte/agent-memory-core) — the memory layer for long-horizon agents. Open source, Apache 2.0. AMB v2.3 benchmark: **99.2% top-1 accuracy** at 250 queries × 2,300 confusers, where every context-dump and word-overlap baseline scores 0.0% top-1.

## License

Apache 2.0 — see [`LICENSE`](./LICENSE).

The analysis methodology and this repository's contents are Apache 2.0. The **Divergence Dataset itself** (74,985 prompts + multi-model responses) is licensed separately — commercial and academic licenses available. Contact `hello@divergencerouter.com`.

## Contact

- Site: [divergencerouter.com](https://divergencerouter.com)
- Email: `hello@divergencerouter.com`
- Companion: [agent-memory-core](https://github.com/atw4757-byte/agent-memory-core)
