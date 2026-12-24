---
tags:
  - project
  - AI
  - homelab
  - local-ai
status: Active
deadline:
created: 12/22/2026, 23:20
updated: 12/22/2026, 23:20
---
parts: [[Local AI Server - Budget Tier]] · [[Local AI Server - Mid Tier]] · [[Local AI Server - High-End Tier]] · [[Local AI Server - Software Stack]]

> [!summary] Project Goal
> Run my own AI on my own hardware that works like Claude Code/Codex: edits files and codes, reviews my work, uses skills, searches the web, and drives my browser. Long term, I rely on it **instead of** Claude or Codex.

###  Next Actions
- [ ] **Do this before buying anything:** put ~\$5 on an API and use the same open models in OpenCode for a week of real work (see The \$5 test)
- [ ] Open the Legion and check: PSU label, free RAM slots, GPU clearance, NVMe size
- [ ] Pick a tier from the test result
- [ ] Set up the [[Local AI Server - Software Stack]] (it is the same for every tier)

###  Project Notes & Resources
#### **Short answer**
- **The software is the same in all three tiers.** All 5 of my requirements work on every tier. More money buys a smarter model, more speed and longer context
- **No tier matches the best Claude model.** The best open model I can run at home scores a bit over half of Claude Opus 5.6 on an independent index (table below)
- **Start with Budget Route A (~\$550–705).** Then grow into the Mid Tier 2× RTX 3090 build only if I actually hit the limits
- A bigger box doesn't fix a model that isn't smart enough, so test the model first

#### **The three tiers**
| | Budget | Mid | High-End |
|---|---|---|---|
| **My pick** | used RTX 3060 12GB + 32GB RAM in the Legion | separate 2× RTX 3090 tower | Mac Studio M5 Ultra 256GB |
| **Cost** | **~\$550–705** | **~\$4,700–5,300** | **~\$10,800** |
| **Main model** | Qwen4-35B-A3B | Qwen3.8-Flash-Next | DeepSeek V4.1 Flash |
| **Speed (reported)** | ~55–70 tok/s | ~84 tok/s | ~73–92 tok/s |
| **Independent score** | 24 | ~28 | 38 |
| **Feels like** | good junior dev, needs small clear tasks | same but handles bigger repos, fewer misses | handles long multi-step tasks |
| **Room to grow** | swap the GPU | add RAM, swap GPUs | none, buy a new one |
| **Power (3 hrs/day of use)** | ~\$5/month extra | ~\$40/month | ~\$14/month |
| **Details** | [[Local AI Server - Budget Tier]] | [[Local AI Server - Mid Tier]] | [[Local AI Server - High-End Tier]] |

- tok/s = tokens per second, how fast it writes. 30+ feels fine for coding
- power uses SCE's average of 34.5¢/kWh

#### **How close is this to Claude?**
Artificial Analysis Intelligence Index, higher is better, checked 12/22/2026:

| Model | Score | Where it runs |
|---|---|---|
| Claude Opus 5.6 (max) | **65** | cloud only |
| Kimi K3.1 Pro | 43 | too big for any tier here |
| DeepSeek V4.1 Flash 1214 | **38** | High-End (Mid can run it, but slowly or heavily compressed) |
| Qwen3.8-Flash-Next | **~28** (from press, not the index page) | Mid, or Budget Route C |
| GLM-5.3-Flash | 26 | High-End |
| Qwen4-35B-A3B | **24** | Budget |

- these scores are for the **full-size** models. At home I run compressed (quantized) versions, which lose some quality
- the gap is smaller on well-defined coding tasks. On DeepSWE v1.1, Qwen4-35B reports 61.8 vs 73.7 for Claude Opus 5 (the Qwen number comes from Unsloth, who ship the model files, so treat it as optimistic)
- the gap is bigger on long terminal tasks. On Terminal-Bench 4.1, Qwen4-35B gets 21.2 and DeepSeek V4.1 Flash 1214 gets 61.1 (both reported by their makers)

#### **The \$5 test**
- the same open models are sold through APIs for cents. Qwen4-35B is \$0.06 per 1M tokens in and \$0.36 per 1M out
- point OpenCode (already on my Mac) at each model and do a normal week: class projects, FitScape, homelab scripts
- decide with this:

| What happened | What to do |
|---|---|
| Qwen4-35B was good enough | Budget Route A |
| Only Qwen3.8-Flash-Next was good enough | Budget Route C, or Mid |
| Only DeepSeek V4.1 Flash was good enough | High-End, or keep paying for a cloud model |
| None were good enough | don't buy yet, retest in 6 months |

- don't paste private stuff during the test, since it does go to someone else's server

#### **Is it worth the money?**
Months until the hardware costs less than a subscription (ignores power):

| | vs \$20/month plan | vs \$100/month plan | vs \$200/month plan |
|---|---|---|---|
| Budget (~\$630) | 32 | 6 | 3 |
| Mid (~\$5,000) | 250 | 50 | 25 |
| High-End (~\$10,800) | 540 | 108 | 54 |

- on money alone only the Budget tier pays off
- the real reasons to go bigger: privacy, no rate limits, nobody can change or remove my model, and learning how it works

#### **Growth path**
```mermaid
flowchart LR
    T["$5 API test"] --> A["Budget A<br/>RTX 3060 + 32GB RAM"]
    A -->|"hits limits"| B["Budget C<br/>RTX 3090 + 64GB RAM"]
    B -->|"want it separate"| M["Mid<br/>new tower, move the 3090,<br/>add a 2nd 3090"]
    A -.->|"model not smart enough"| H["High-End<br/>Mac Studio 256GB"]
    M -.-> H
```
- the 3090 moves from the Legion into the Mid tower, so that money isn't wasted

---

> [!question] Confusions & Questions
> - Hardware prices are unusually high right now because of the memory shortage (32GB of DDR4 was \$60–90 in Oct 2025, now ~\$190–270). Waiting could help, but nobody agrees on when it ends.
> - Models change every few months. Qwen4-35B is under a month old. Recheck the model picks before buying.

### Sources
- Scores: [Artificial Analysis](https://artificialanalysis.ai/models/open-source) · [DeepSWE leaderboard](https://www.benchleader.com/benchmarks/deepswe) · [Qwen4 guide](https://unsloth.ai/docs/models/qwen4) · [DeepSeek V4.1 Flash guide](https://unsloth.ai/docs/models/deepseek-v4.1-flash) · [Qwen4 coverage with API price](https://www.trendingtopics.eu/qwen4-35b-alibaba-open-weight-artificial-analysis-en/)
- Power rate: [SCE rate advisory](https://www.sce.com/save-money/rates-financing/sce-rate-advisory)
