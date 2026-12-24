---
tags:
  - AI
  - homelab
  - local-ai
status: Active
deadline:
created: 12/22/2026, 23:20
updated: 12/22/2026, 23:20
---
↑ [[Local AI Server]] · before [[Local AI Server - Mid Tier]] · setup [[Local AI Server - Software Stack]]

> [!summary] Tier Goal
> The cheapest hardware that runs the strongest open models at home. **Pick: Mac Studio M5 Ultra with 256GB, ~\$10,800.** It's the cheapest way to run DeepSeek V4.1 Flash at a comfortable speed.

###  Next Actions
- [ ] Use DeepSeek V4.1 Flash through an API for a full month before even considering this
- [ ] Check Apple's store for the real 256GB price and wait time

###  Project Notes & Resources
#### **What "unified memory" means**
- normal PC: the GPU has its own small, very fast memory (24–96GB). The rest of the RAM is far away and slow
- unified: CPU and GPU share one big pool (128–512GB), so a huge model fits in one place
- **NVIDIA's unified option is the DGX Spark.** Its RTX cards, even the \$16,000 one, are not unified
- the catch is **bandwidth**, how fast that memory can be read. It sets the writing speed:

| Machine | Memory | Bandwidth |
|---|---|---|
| DGX Spark | 128GB | 273 GB/s |
| Mac Studio M5 Max | 128GB | 614 GB/s |
| Mac Studio M5 Ultra | 96–512GB | 1,200 GB/s |
| RTX PRO 6000 (not unified) | 96GB | 1,790 GB/s |

#### **Routes compared**
| | Route A: M5 Ultra 256GB | Route B: 2× DGX Spark | Route C: RTX PRO 6000 96GB | Route D: M5 Ultra 512GB |
|---|---|---|---|---|
| **Cost** | **~\$10,800** | **~\$13,900** + link cable | **~\$16,000–18,000** + a PC | **\$22,299** |
| **Memory** | 256GB | 2× 128GB | 96GB + PC RAM | 512GB |
| **Best model** | DeepSeek V4.1 Flash | DeepSeek V4.1 Flash | Qwen3.8-Flash-Next | GLM-5.3 (744B), or DeepSeek less compressed |
| **Speed** | ~73–92 tok/s | ~35 tok/s | ~105 tok/s | ~17–26 tok/s on GLM (estimates) |
| **CUDA** | no | **yes** | **yes** | no |
| **Upgradeable** | no | add more units | yes, it's a PC | no |
| **Power** | 385W max, 9W idle | not checked | up to 600W + PC | 385W max, 9W idle |

- Route A price is worked out from Apple's options: \$5,499 base + \$1,300 for the 80-core chip + \$4,000 for 256GB
- Route C can also run DeepSeek at ~86 tok/s, but only heavily compressed and with part of it in PC RAM

#### **Pros / Cons**
| Route | Pros | Cons |
|---|---|---|
| **A: M5 Ultra 256GB** | cheapest at this level · fast · silent · ~\$14/month power · one box, simple setup · also runs GLM-5.3-Flash at 4-bit | no CUDA, so weak for training and some AI tools · can't add memory · compressed (2–3 bit) DeepSeek only |
| **B: 2× DGX Spark** | real NVIDIA software, same as data centers · best for learning CUDA and fine-tuning · can add units | half the speed of the Mac for more money · linking two machines is extra setup · price went from \$3,999 to ~\$6,950 each |
| **C: RTX PRO 6000** | fastest by far at reading prompts (~5,100 tok/s) · runs every tool · full NVIDIA support | price doubled this year (\$8,565 → \$16,000) · 96GB doesn't fit the best models · still needs a PC |
| **D: M5 Ultra 512GB** | most memory in one box · biggest models fit | 2x the price of A · the biggest models are slow on it · DeepSeek already runs well on A |

#### **Can I fully rely on it?**
- **yes for:** almost everything I use Claude Code for today, including long multi-step tasks
- **still behind Claude:** 38 vs 65 on the independent index, and that's before compression
- one person ran 3 real agent tasks in OpenCode on this exact setup (Route A + DeepSeek) and scored them 92/100 on average. That's a tiny test, but it's the right kind of test

#### **Honest take**
- ~\$10,800 is **9 years** of a \$100/month plan, and the hardware will be old in 4–5
- the open models keep getting smaller **and** better. DeepSeek went from 31 to 38 on the index between its October and December versions, on the same hardware
- so waiting is a real option: start on Budget and buy this level later, when it does more for less
- buy it now only if privacy and owning everything are worth more to me than the money

---

> [!question] Confusions & Questions
> - One buyer's guide says Apple pulled the 256GB option in May 2026, but later sources list it on the new M5 Ultra. Confirm on Apple's site.
> - If I want to train or fine-tune models, not just run them, the Mac is the wrong pick. Then compare Route B with the 2× 3090 tower in [[Local AI Server - Mid Tier]].

### Sources
- Speeds: [DeepSeek V4.1 Flash](https://llamaperf.com/model/deepseek-v4-1-flash) · [M5 Ultra 256GB](https://llamaperf.com/gpu/m5-ultra-256gb) · [2× DGX Spark](https://flowtivity.ai/blog/deepseek-v41-flash-dual-dgx-spark-agent/) · [RTX PRO 6000](https://llamaperf.com/gpu/rtx-pro-6000) · [GLM-5.3 on M5 Ultra (estimate)](https://llmcheck.net/models/glm-53-on-m5-ultra/)
- Model sizes: [DeepSeek V4.1 Flash](https://unsloth.ai/docs/models/deepseek-v4.1-flash) · [GLM-5.3](https://unsloth.ai/docs/models/glm-5.3) · [GLM-5.3-Flash](https://unsloth.ai/docs/models/glm-5.3-flash)
- Prices: [Mac and Spark](https://aliteq.com/mac-studio-m4-max-vs-gb10-strix-halo-local-ai-benchmark) · [512GB Mac](https://www.samcodeman.com/writing/m5-ultra-mac-studio-local-llm-benchmarks) · [RTX PRO 6000](https://www.tomshardware.com/pc-components/gpus/nvidia-doubles-rtx-pro-6000-blackwells-msrp-to-a-staggering-usd16-000-96gb-card-started-pre-orders-below-usd8-000-last-year)
