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
↑ [[Local AI Server]] · before [[Local AI Server - Budget Tier]] · next [[Local AI Server - High-End Tier]] · setup [[Local AI Server - Software Stack]]

> [!summary] Tier Goal
> A separate AI machine, so the media server stays untouched and I have room to grow. **Pick: a tower with 2× used RTX 3090, ~\$4,700–5,300.** If I want quiet and simple instead, get the Mac Studio.

###  Next Actions
- [ ] Only start here if Budget wasn't enough, or the \$5 test said I need the bigger model
- [ ] Recheck prices, they move every month right now

###  Project Notes & Resources
#### **What the extra money buys**
- a bigger model: **Qwen3.8-Flash-Next** (125B, 6B active), which needs ~75–110GB of memory
- it can see images, so screenshots and the browser work well
- longer context, so it can hold more of a repo at once
- if I break it, Jellyfin and photos keep running

#### **Routes compared**
| | Route A: 2× RTX 3090 tower | Route B: Mac Studio M5 Max 128GB | Route C: Strix Halo mini PC 128GB |
|---|---|---|---|
| **Cost** | **~\$4,700–5,300** | **\$5,099** (512GB SSD) | **~\$3,500–4,139** |
| **AI memory** | 48GB GPU + 64GB RAM | 128GB shared | 128GB shared |
| **Flash-Next writes** | ~84 tok/s | ~69 tok/s | ~25 tok/s (up to ~47 tuned) |
| **Reads long prompts** | ~3,400 tok/s | ~1,000 tok/s | ~1,300–1,700 tok/s |
| **Qwen4-35B** | very fast | fast | fast |
| **DeepSeek V4.1 Flash** | only with a lot more RAM | ~27 tok/s, heavily compressed | ~7–15 tok/s |
| **OS** | Linux | macOS | Linux or Windows |
| **Upgradeable** | **yes, every part** | no | no (memory is soldered) |
| **Power** | ~700W under load, ~\$40/month | 200W max, 7W idle, ~\$8/month | low |

- **reading speed matters a lot for agents.** Every step resends the files, tools and history, so slow reading means waiting before each action
- speeds are community reports, not controlled tests

#### **Pros / Cons**
| Route | Pros | Cons |
|---|---|---|
| **A: 2× 3090** | fastest at reading and writing · NVIDIA/CUDA, so every AI tool works, plus training for class · reuses a 3090 from [[Local AI Server - Budget Tier]] · can add RAM or swap GPUs | loud, hot, big · highest power bill · used cards, no warranty · I build and fix it myself |
| **B: Mac Studio** | silent, tiny, cheap to run · easiest setup · Apple warranty · good resale | can't add memory, ever · no CUDA · slower at reading long prompts · 512GB SSD fills up fast |
| **C: Strix Halo** | cheapest way to get 128GB · small and low power · normal Linux box | slowest of the three · AMD setup takes more tinkering · no upgrades |

#### **Route A parts**
| Part | Price | Source of price |
|---|---|---|
| 2× used RTX 3090 24GB | ~\$3,200–3,400 | tracked eBay sales |
| 64GB DDR4 | ~\$400–560 | Aug–Oct 2026 listings |
| used CPU + board with 2 GPU slots | ~\$400–500 | **my estimate** |
| 1200W+ PSU, case, fans | ~\$350–400 | **my estimate** |
| 2TB NVMe | ~\$350–440 | **my estimate**, check first |
| **Total** | **~\$4,700–5,300** | |

- 128GB of RAM instead of 64GB takes it from ~84 to ~111 tok/s
- already have a 3090 from Budget? Then this is ~\$3,100–3,600 more

#### **What about upgrading the current server entirely?**
- same parts as Route A, but the media server moves onto the new machine too
- **pro:** one box, one power bill, sell the Legion
- **con:** AI experiments and my photos end up on the same machine again. I'd have to move the disks, the VM and the GPU passthrough
- **verdict:** keep them separate. The Legion is fine as a media server

#### **Looked at and dropped**
- **DGX Spark 128GB (~\$6,950):** costs more than all three and writes at ~30 tok/s. Only makes sense for CUDA in a small box, or as a pair (see [[Local AI Server - High-End Tier]])
- **Intel Arc Pro B70 32GB (~\$1,500–2,000):** more memory than a 3090 for similar money, but slower memory and weaker software support
- **RTX 5060 Ti 16GB (~\$780–800):** more than double a used 3060 for 4GB more

#### **Can I fully rely on it?**
- **yes for:** nearly all school and personal projects, multi-file features, longer agent sessions, private documents
- **not reliably for:** the hardest debugging, or huge unattended jobs
- this is the first tier where I'd be comfortable cancelling a subscription, **if** the \$5 test with Flash-Next went well

---

> [!question] Confusions & Questions
> - Flash-Next uses the **Qwen Community License**, not Apache 2.0 like Qwen4-35B. Fine for personal use, but read it before building a product on it.
> - Can my room's circuit handle it? Two 3090s plus a PC is close to 900W, so don't share the outlet with a heater or AC.

### Sources
- Speeds: [2× RTX 3090](https://github.com/DominikBucko/qwen38-flash-next-2x3090) · [M5 Max 128GB](https://llamaperf.com/gpu/m5-max-128gb) · [Strix Halo](https://llamaperf.com/gpu/strix-halo-128gb) · [Strix Halo + OpenCode in real use](https://shaneburrell.com/insights/one-brain-strix-halo-opencode-web/) · [DGX Spark](https://llamaperf.com/gpu/dgx-spark) · [DeepSeek V4.1 Flash](https://llamaperf.com/model/deepseek-v4-1-flash)
- Prices: [Mac vs Spark vs Strix Halo, Dec 2026](https://aliteq.com/mac-studio-m4-max-vs-gb10-strix-halo-local-ai-benchmark) · [RTX 3090](https://www.pcprice.watch/search/RTX3090)
- Power: [Apple's Mac Studio numbers](https://support.apple.com/en-us/102027)
