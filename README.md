# Daily AI Intel Brief 🤖

A self-hosted 5-agent AI pipeline that delivers a personalized daily intelligence briefing every morning — automatically.

> *"I didn't subscribe to the future. I built it."*

---

## What It Does

Every morning at 6am, this system:
1. Searches the web in real-time across 5 intelligence domains
2. Summarises findings using Claude AI
3. Compiles everything into one clean briefing file
4. Drops it on my desktop — ready to read with coffee

No subscriptions. No algorithm deciding what I see. Just signal.

---

## The 5 Agents

| Agent | Coverage |
|-------|----------|
| Agent 1 — AI & Tech News | Latest developments in AI and technology |
| Agent 2 — Business Intelligence | Investments, funding, layoffs, market movements |
| Agent 3 — Podcast Summaries | Lex Fridman, Dwarkesh, Latent Space, No Priors, Hard Fork |
| Agent 4 — Futuristic AI | Emerging AI projects, SpaceX, frontier tech |
| Agent 5 — AI Research | Latest papers from Anthropic, OpenAI, DeepMind, Meta AI |

---

## What Makes This Different

Most AI newsletters give you news headlines. This system includes:
- **Research papers** — actual findings from frontier AI labs
- **Podcast insights** — key takeaways from the conversations shaping the field
- **Real-time search** — not cached, not curated — live web results every morning

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| [n8n](https://n8n.io) (self-hosted) | Workflow orchestration |
| [Claude AI](https://anthropic.com) (Haiku) | Summarisation and reasoning |
| [Tavily](https://tavily.com) | Real-time web search |
| Windows / Node.js | Local hosting |

---

## Architecture

```
Schedule Trigger (6am daily)
    ↓
Agent 1: AI & Tech News ──┐
    ↓                      │
Agent 2: Business Intel    ├── All share Claude + Tavily
    ↓                      │
Agent 3: Podcast Summaries │
    ↓                      │
Agent 4: Futuristic AI     │
    ↓                      │
Agent 5: AI Research ──────┘
    ↓
Code Node (compiles all outputs)
    ↓
Convert to File
    ↓
.txt briefing saved to desktop
```

60-second wait nodes between each agent manage API rate limits.

---

## Cost

| Service | Cost |
|---------|------|
| n8n (self-hosted) | Free |
| Tavily | Free (1,000 searches/month) |
| Anthropic API | ~$3–5 CAD/month |
| **Total** | **~$3–5 CAD/month** |

---

## Files in This Repo

| File | Description |
|------|-------------|
| `workflow.json` | n8n workflow — import directly into your n8n instance |
| `Daily_AI_Intel_Brief_Build_Log.docx` | Full build log with all failures, fixes, and lessons learned |

---

## How to Use

1. Install [n8n](https://docs.n8n.io/hosting/) locally or on a server
2. Import `workflow.json` into your n8n instance
3. Add your [Anthropic API key](https://console.anthropic.com) and [Tavily API key](https://tavily.com)
4. Update the file output path to match your system
5. Activate the workflow

---

## What I Learned Building This

Built in one day from zero n8n knowledge. Hit 10 real failures including SMTP DNS blocks, Node.js version conflicts, API rate limits, and file permission errors. Every failure is documented in the build log with the root cause and fix.

The full story is in `Daily_AI_Intel_Brief_Build_Log.docx`.

---

## What's Next

- [ ] Airtable memory — 30-day story tracking so agents follow up on ongoing stories
- [ ] Move to cloud server (Hetzner) for device independence
- [ ] Upgrade to Claude Sonnet on higher API tier
- [ ] Email delivery via SendGrid
- [ ] Traffic Intel System — civic incident reporting pipeline using the same architecture

---

*Built by [Amrita Muraleedharan](https://github.com/amritam-ai) — AI Engineer & Builder, Calgary AB*
