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
↑ [[Local AI Server]] · hardware [[Local AI Server - Budget Tier]] · [[Local AI Server - Mid Tier]] · [[Local AI Server - High-End Tier]]

> [!summary] Goal
> The software that turns a model into something like Claude Code. It's the same on every tier, only the model name changes. **Pick: OpenCode on my Mac, talking to a model on the server.**

###  Next Actions
- [ ] Try OpenCode with an API model first (the \$5 test in [[Local AI Server]])
- [ ] Add web search and the browser one at a time, testing each
- [ ] Only then swap the API model for my own

###  Project Notes & Resources
#### **How it fits together**
```mermaid
flowchart LR
    subgraph Mac["My Mac"]
        OC["OpenCode<br/>(harness)"]
        F["my code + skills"]
        CH["my Chrome"]
        OC --> F
        OC -->|"Playwright MCP"| CH
    end
    subgraph Server["AI server"]
        M["model engine"]
        S["SearXNG<br/>(web search)"]
    end
    OC -->|"Tailscale"| M
    OC -->|"Tailscale"| S
```
- **model** = the brain, only reads and writes text
- **engine** = runs the model and gives it an API (llama.cpp, Strata, vLLM, Ollama)
- **harness** = the hands: edits files, runs commands, loads skills. Claude Code and Codex are harnesses
- the harness runs on my Mac because that's where my code and browser are

#### **My 5 requirements**
| # | I need | How | Works? |
|---|---|---|---|
| 1 | write, create, edit files and code | OpenCode, built in | yes |
| 2 | review my work, flesh out ideas | OpenCode, plus skills like `ponytail-review` | yes, quality depends on the model |
| 3 | use Claude/Codex skills | OpenCode reads `~/.claude/skills` and `~/.agents/skills` by itself | **mostly**, see below |
| 4 | search the web, check facts, academic sources | SearXNG on the server + `mcp-searxng` | yes |
| 5 | see and control my browser | Playwright MCP + its Chrome extension | yes, on tabs I pick |

#### **Harness compared**
| | OpenCode | Codex CLI | Claude Code |
|---|---|---|---|
| Already on my Mac | yes (v2.0.21) | yes (0.166.0) | yes |
| Local models | any engine | Ollama or LM Studio, with `codex --oss` | works through Ollama, but **Anthropic doesn't support non-Claude models** |
| Reads Claude skills | **yes** | Codex skills, same `SKILL.md` format | yes |
| Open source | yes | yes | no |
| Risk | updates often change the config | made for OpenAI's models | an update could break it at any time |

- **pick OpenCode.** The goal is to not depend on Claude or Codex, so the harness shouldn't either

#### **Engine compared**
| Engine | Use it when | Watch out |
|---|---|---|
| **Ollama** | first try, easiest | its default settings ran Qwen4 at 21 tok/s on a card that can do 158 |
| **llama.cpp** | the reliable default | more flags to learn |
| **Strata** | small GPU + RAM, like [[Local AI Server - Budget Tier]] Route A | fastest there, but a young project |
| **vLLM** | 2 GPUs, or several users at once | hardest setup |

#### **Skills (3)**
- a skill is a folder with a `SKILL.md`, and it's an open standard now. My synced ones (`pdf`, `docx`, `xlsx`, `pptx`, `deep-research`, `skill-creator`) are in a folder OpenCode already searches
- **should carry over:** skills that are instructions + scripts
- **won't carry over:** skills that need Claude's own tools (`computer-use`, `built-in-browser`, `chrome-browser`) and Claude plugins with hooks
- ponytail has an OpenCode version and it's already in my config
- making my own: put it in `~/.agents/skills/<name>/SKILL.md` so any harness can find it
- small models follow short skills much better than long ones

#### **Web search (4)**
- **SearXNG** is a private search engine that asks many others at once. It runs in Docker next to my other containers, free, no API key
- it includes arXiv, Crossref, Semantic Scholar, Google Scholar and PubMed for academic sources
- it needs JSON output turned on in `settings.yml`, or the AI can't use it
- **rule for research:** ask for a link with every claim and open the link. Small models do make up citations

#### **Browser (5)**
| Option | What it does | Verdict |
|---|---|---|
| **Playwright MCP + extension** | uses my real Chrome with my logins, but only the tabs I pick | **pick** |
| Chrome DevTools MCP (`--autoConnect`) | connects to running Chrome 144+, great for debugging my own sites | add later for web dev |
| Playwright MCP alone | opens its own separate browser | safest for random sites |

- not the same as a built-in browser pane. It's my normal Chrome, with the AI's tabs in a colored group
- Qwen4, Qwen3.8-Flash-Next and DeepSeek V4.1 Flash can all look at screenshots. DeepSeek needs its extra vision file

#### **Config**
Merge into `~/.config/opencode/opencode.jsonc` (I already have a config, so don't replace it). Swap `<server>` for the Tailscale name.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "homelab": {
      "name": "Homelab",
      "env": ["HOMELAB_AI_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://<server>:8085/v1" },
      "models": {
        "qwen4-35b": {
          "name": "Qwen4 35B",
          "capabilities": { "tools": true, "input": ["text", "image"], "output": ["text"] },
          "limit": { "context": 65536, "output": 16384 }
        }
      }
    }
  },
  "mcp": {
    "servers": {
      "searxng": {
        "type": "local",
        "command": ["npx", "-y", "mcp-searxng"],
        "environment": { "SEARXNG_URL": "http://<server>:8888" }
      },
      "playwright": {
        "type": "local",
        "command": ["npx", "-y", "@playwright/mcp@latest", "--extension"]
      }
    }
  },
  "permissions": [
    { "action": "read", "resource": "*", "effect": "allow" },
    { "action": "read", "resource": "*.env", "effect": "deny" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "ask" },
    { "action": "playwright_*", "resource": "*", "effect": "ask" }
  ]
}
```

Starting the model on the server with llama.cpp, for a 12GB card:

```bash
llama-server -m Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  -ngl 99 --n-cpu-moe 28 -c 65536 \
  -ot per_layer_token_embd=CPU --jinja \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 \
  --host 0.0.0.0 --port 8085 --api-key-file /path/to/key
```
- `--n-cpu-moe 28` keeps part of the model in RAM. Lower = faster, until the GPU runs out of memory
- OpenCode wants at least 64K of context (`-c 65536`)
- for images, also load the model's `mmproj` file with `--mmproj`
- port 8080 is already qBittorrent on my server, so this uses 8085

#### **Safety**
- **never forward the model's port on the router.** Tailscale only, plus an API key. Ollama has no password at all by default
- **a web page can trick the AI.** Hidden text on a site can tell it to do things (prompt injection), and running locally doesn't prevent it. Small models may fall for it more easily
- so: make a **separate Chrome profile** for the AI with no bank, email or school logins
- keep "ask" on for shell and browser actions, and always work inside a git repo so I can undo
- don't give it SSH access to the media server

#### **What I give up compared to Claude Code**
- nobody fixes it for me when it breaks
- slower on hard problems and more retries
- no phone app or cloud sessions, unless I set up OpenCode's web version over Tailscale
- if the server is off, so is my AI

---

> [!question] Confusions & Questions
> - Haven't tested any of this yet. The config follows OpenCode's v2 docs, but expect to fix a few things on the first run.
> - MCP tools use up context. If the model gets confused, turn off the browser when I'm not using it.

### Sources
- OpenCode: [skills](https://opencode.ai/docs/skills) · [MCP](https://opencode.ai/docs/mcp-servers) · [providers](https://opencode.ai/docs/providers) · [permissions](https://opencode.ai/docs/permissions)
- Other harnesses: [Codex local mode](https://developers.openai.com/codex/config-advanced) · [Claude Code gateways](https://code.claude.com/docs/en/llm-gateway) · [Ollama + Claude Code](https://docs.ollama.com/integrations/claude-code)
- Tools: [mcp-searxng](https://github.com/ihor-sokoliuk/mcp-searxng) · [Playwright extension](https://github.com/microsoft/playwright/tree/main/packages/extension) · [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- Engines: [Strata](https://github.com/Niko1221/Strata) · [Ollama vs llama.cpp test](https://computingforgeeks.com/run-qwen4-35b-a3b-locally/) · [llama.cpp flags on 12GB](https://allsmartllm.com/en/engineering/qwen4-35b-a3b-12-gb-vram/)
- Security: [Brave on prompt injection](https://brave.com/blog/indirect-prompt-injection/)
