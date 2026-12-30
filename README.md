# ShipAgent

**Self-hosted AI Agent Studio & Runtime built with Next.js 16, AI SDK v7, Drizzle (`@libsql/client` / Turso), Better Auth, and MCP.**

Build, gate, and ship human-in-the-loop AI agents on your own stack — with per-tool **Approve / Deny** pauses, hard daily USD cost caps, live cross-model run replay, and Zero-Key Demo Mode out of the box.

> **This repository is the public overview for ShipAgent.**  
> Paid source code (**Core** and **Pro**) is delivered privately via download (and optional private GitHub access for Pro buyers).

---

## Live Demo

- **Try it live (Zero-Key Demo Mode):** `[YOUR_CUSTOM_DOMAIN]` *(coming live shortly)*

---

## What's Inside ShipAgent

| Capability | Description |
| --- | --- |
| **Agent Studio (`/agents`)** | Visual builder with 3 starter templates (**Lead Ops**, **Support Triage**, **Research Analyst**), 8 typed Zod tools, per-tool HITL gates, and JSON / TypeScript export |
| **Human-in-the-Loop Gates** | Pause high-impact tool calls (`sendEmail`, `issueRefund`) mid-stream for reviewer **Approve / Deny** before execution resumes |
| **Multi-Provider Connections** | Connect **Google Gemini**, **OpenAI Codex**, or **Anthropic Claude** (API key or subscription token) with live model fetching — or test immediately in Zero-Key Demo Mode |
| **Spend Control** | Per-run token & USD accounting with hard HTTP `429` daily budget caps |
| **Cross-Model Run Replay** | Persist every step, input, output, latency, and decision in SQLite / Turso and re-run traces on another model side-by-side |
| **Live MCP Runtime *(Pro)*** | Connect `@modelcontextprotocol/sdk` MCP servers alongside Resend email and Tavily / Firecrawl web research adapters |
| **Headless API & Credits *(Pro)*** | Trigger agents programmatically via `POST /api/agents/[id]/run`, optional atomic credit deduction (`402`), Promptfoo eval suite, and Docker + Vercel configs |

---

## Pricing (Early-Bird Launch — First 15 Buyers)

| Tier | Early-Bird Price | Regular Price | What You Get |
| --- | :---: | :---: | --- |
| **Core** *(Solo Commercial)* | **\$29 one-time** | \$49 | Full Agent Studio, 3 templates, 8 tools, 4-step `/onboarding`, Gemini/Codex/Claude + Zero-Key Demo, SQLite/Turso replay, daily USD caps, Better Auth (`shipagent-core.zip`) |
| **Pro** *(Unlimited Clients)* | **\$99 one-time** | \$149 | Everything in Core + live MCP runtime, Resend & Tavily/Firecrawl adapters, headless API trigger, atomic credit ledger, Promptfoo evals, Docker + Vercel configs, lifetime updates, and optional **private GitHub repo invite** (`shipagent-pro.zip`) |

### Buy ShipAgent
- **Dodo Payments (Primary Checkout):** `[DODO_CHECKOUT_LINK]`
- **Gumroad Listing:** `[GUMROAD_LISTING_LINK]`

---

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack), TypeScript, Tailwind CSS v4
- **Agent Engine:** Vercel AI SDK v7, Zod v4, `@modelcontextprotocol/sdk`
- **Database & Auth:** Drizzle ORM, `@libsql/client` (local SQLite or Turso), Better Auth
- **Testing & Evals:** Vitest (38 unit tests), Promptfoo (`promptfoo.yaml` in Pro)
- **Deployment:** Vercel, Docker (`Dockerfile` + `docker-compose.yml` in Pro), or any Node 22 VPS

---

## Questions / Commercial Inquiries

Built by [@Lordporus](https://github.com/Lordporus).  
Commercial & license details are included in the Core and Pro packages.
