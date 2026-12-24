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
↑ [[Local AI Server]] · next [[Local AI Server - Mid Tier]] · setup [[Local AI Server - Software Stack]]

> [!summary] Tier Goal
> Keep the Legion server I already have and add only what it needs to run a real coding model. **Pick: Route A, a used RTX 3060 12GB + 32GB of RAM, ~\$550–705.**

###  Next Actions
- [ ] Open the case: read the PSU label, count free RAM slots, measure GPU length
- [ ] On the Proxmox host: check NVMe size and free space
- [ ] Run the \$5 test from [[Local AI Server]] first

###  Project Notes & Resources
#### **What I have now** (checked on the server 12/22/2026)
| Part | Have | Problem for AI |
|---|---|---|
| GPU | GTX 1660 Super, 6GB | too small, 12GB is the realistic minimum |
| RAM | 16GB total, 12GB given to the media VM, ~6.7GB free | not enough to hold the rest of the model |
| CPU | i5-10400, 6 cores | ok |
| PSU | 400W (probably, check the label) | too small for a 3090, tight for a 3060 |
| Disk | 51GB free on the VM's system disk | Qwen4 is ~36GB, Flash-Next ~129GB |
| `/data` | 5.6TB free, USB hard drives | **don't run models from it.** Model speed dropped from ~25 to ~10 tok/s on a hard drive in one test |

- **\$0 option:** not usable. A very compressed Qwen4 needs 12–16GB of combined memory, and at that size the model can get stuck in loops. It would also fight Jellyfin and Immich for memory
- the case is easier than most prebuilts: the board uses a normal 24-pin ATX power connector, supports 128GB of RAM (4 slots), and Lenovo sold this exact model with an RTX 3060 12GB

#### **Why 12GB can run a 35B model**
- Qwen4-35B is a **mixture of experts**: 35B parameters, but only ~3B are used per token
- the busy parts sit on the GPU, the rest waits in system RAM, and a big lookup table stays on the SSD
- so I need GPU + RAM + NVMe together, not just a giant GPU

#### **Routes compared**
| | Route A: RTX 3060 12GB | Route B: RTX 3090 24GB | Route C: RTX 3090 + 64GB RAM |
|---|---|---|---|
| **Buy** | used 3060 (\$300–340), 32GB DDR4 (\$190–270), 750W PSU (\$60–95) | used 3090 (~\$1,600–1,700), 32GB DDR4, 750–850W PSU (\$60–120) | used 3090, 64GB DDR4 (\$400–560), 750–850W PSU |
| **Total** | **~\$550–705** | **~\$1,850–2,090** | **~\$2,060–2,380** |
| **Best model** | Qwen4-35B-A3B | Qwen4-35B-A3B, all on the GPU | Qwen3.8-Flash-Next (125B) |
| **Speed** | 57–71 tok/s on a very similar PC | ~110–170 tok/s | ~35 tok/s or a bit less |
| **Reads long prompts** | ~1,400 tok/s | ~2,000–4,600 tok/s | ~1,450–2,150 tok/s |
| **Power (3 hrs/day)** | ~\$5/month | ~\$11/month | ~\$11/month |

- Route A speed is from someone's RTX 3060 + i7-11700 + DDR4 machine, the closest match to mine I found. Mine has 2 fewer cores and slower RAM, so expect a little less
- Route C speed is from a test limited to 8 CPU cores. I have 6, so it could be slower

#### **Pros / Cons**
| Route | Pros | Cons |
|---|---|---|
| **A** | cheapest by far · fits the case · low power · runs the same model as Route B | 12GB limits long context · weaker on hard, multi-step tasks |
| **B** | 2–3x faster · room for long context · the card moves to a Mid build later | 3x the price for the **same model** · 350W of heat next to my hard drives · used card, no warranty |
| **C** | smarter model than A or B · 128K context · best use of the Legion | slowest writer of the three · needs ~130GB of NVMe space · longest setup |

**Good for the whole tier**
- one machine to maintain, already running 24/7
- the new GPU also replaces the 1660 Super for Jellyfin transcoding and Immich

**Bad for the whole tier**
- AI and media share one GPU. A big transcode during a coding session will slow both, or run the GPU out of memory
- if I break the VM while setting up AI, Jellyfin and photos go down too, and **photos still have no backup**
- this board is old (PCIe 3.0, DDR4). There's no upgrade past one big GPU

#### **Can I fully rely on it?**
- **yes for:** small features, bug fixes, scripts, explaining code, reviewing a diff, class work, web research with sources
- **not reliably for:** big refactors, long unattended jobs, tricky debugging across many files
- it works if I give it small, clear tasks and check the result

#### **Install order**
1. back up `/data/photos` first
2. swap the PSU, then boot and check that everything still works
3. add RAM and give the VM more of it in Proxmox (12GB → ~40GB)
4. swap the GPU and update the passthrough setting on the VM
5. update the NVIDIA driver (550 now, the newer AI engines want 580+)
6. make the VM's disk bigger, or add an NVMe drive (the Legion has 2 M.2 slots)
7. check Jellyfin transcoding and Immich, **then** start on [[Local AI Server - Software Stack]]

---

> [!question] Confusions & Questions
> - Are 2 RAM slots actually free? If not, the 32GB kit replaces what's there, for 32GB total instead of 48GB. Still enough for Route A.
> - Does a 3090 physically fit? Many are 300mm+ long. Measure before buying Route B or C.
> - A 3060 might run on the 400W PSU, but NVIDIA recommends 550W. Budget for the new one.

### Sources
- My case: [Lenovo spec sheet](https://psref.lenovo.com/syspool/Sys/PDF/Legion/Lenovo_Legion_T5_28IMB05/Lenovo_Legion_T5_28IMB05_Spec.html) · [PSU upgrade thread](https://forums.lenovo.com/t5/Gaming-Desktops/Lenovo-Legion-T5-28imb05-PSU-Upgrade/m-p/5269177)
- Speeds: [Qwen4 on an RTX 3060](https://thomaswildetech.com/blog/2026-12-13/qwen4-35b-a3b-on-a-rtx-3060/) · [Qwen4 on an RTX 3090](https://theneuralfeed.com/tool-guide/qwen4-35b-used-rtx-3090-24gb-2026) · [Flash-Next on one 3090 + 64GB](https://github.com/DominikBucko/qwen38-flash-next-3090) · [Qwen4 memory sizes](https://unsloth.ai/docs/models/qwen4)
- Prices: [RTX 3090](https://www.pcprice.watch/search/RTX3090) · [RTX 3060](https://www.flipifyapp.com/price-tracker/nvidia-geforce-rtx-3060) · [DDR4](https://computingforgeeks.com/best-ddr4-ram-kits/) (64GB prices are from Aug–Oct 2026, the newest I found)
