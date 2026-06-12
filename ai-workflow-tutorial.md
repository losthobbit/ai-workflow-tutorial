# Building a Live Crypto Dashboard — A Modern AI Dev Workflow

> **Purpose:** Demonstrate what a full, professional AI-assisted development workflow looks like in a serious engineering team — from design to deployed product — with AI compressing time at every stage without sacrificing quality.

**What we're building:** A live cryptocurrency price dashboard. React frontend, FastAPI backend proxying the CoinGecko API, real-time price updates via WebSockets.

**Why this app:** It's simple enough to build in one session. It has enough moving parts — a real external API, WebSockets, charting, a two-layer stack — to demonstrate every stage of the workflow meaningfully.

---

## The Stack

| Layer | Tool | Cost |
|-------|------|------|
| Brief / PRD | Notion (AI included) | Free |
| UI Design (AI) | UXMagic (generates into Figma) | Free (30 credits) |
| UI Design (handoff) | Figma | Free |
| Planning | Linear | Free (solo) |
| Pre-build planning | CodeRabbit Issue Planner | Free (trial) |
| Development | Claude Code | ~£16/mo (Claude Pro) |
| Code Review | CodeRabbit | Free (public repos) |
| Deploy | Vercel | Free (hobby) |

---

## Prerequisites

- Accounts created for: Notion, UXMagic, Figma, Linear, GitHub, CodeRabbit, Vercel
- Claude Code installed: `npm install -g @anthropic-ai/claude-code`
- Node.js 18+ and Python 3.11+ installed locally
- A free CoinGecko API key (register at coingecko.com — no credit card)

---

## Stage 1 — The Brief (Notion)

**Goal:** Turn a rough idea into a structured PRD in under 10 minutes.

### What to do

1. Create a new Notion page titled `Crypto Dashboard — PRD`

![Add page](images/notion-add-page.png)

2. Write the following brief in plain English in the page body:

```
We want a live crypto price dashboard. It should show prices for a handful
of major coins, update in real time, and display a price chart for each coin.
It's a single-page app with a React frontend and a Python FastAPI backend.
The backend proxies the CoinGecko API and streams updates to the frontend
via WebSockets. No user accounts. No database. Keep it simple.
```

3. Click the dots in the top-right of the text, click **Ask AI**, and give it this instruction:

```
Expand this into a short PRD. Include: Problem, Goal, Scope (in and out),
Key screens, and Technical approach. Keep it under one page.
Be explicit about what is OUT of scope.
```

4. Review the output.

 It gave me a **Technical approach** section. I've changed it to **Technical constraints** to give Claude the flexibility to make decisions.

```
Technical constraints
- Frontend: React SPA with TypeScript
- Backend: Python FastAPI
- Real-time: WebSockets
- No database — all state in-memory
- CORS locked to frontend origin
- CoinGecko free tier (rate limits apply — backend must handle this)
```

 It generated a list of coins in scope. I chose coins where the values change frequently: `BTC, ETH, SOL, AVAX`

 > **Why this matters:** The PRD becomes the source of truth that feeds every downstream tool — Linear tickets, Claude Code context, and CodeRabbit's Issue Planner. A loose brief produces loose tickets and loose code.

---

## Stage 2 — UI Design (UXMagic + Figma)

**Goal:** Produce a single dashboard screen that becomes the source of truth for the React components.

> **Why UXMagic and not Figma's own AI?** Figma's built-in AI generator (First Draft / Make) sits behind a paid Figma plan — the free tier doesn't include it. We looked at standalone generators like Banani too, but almost all of them paywall the *export to Figma* (~$12/mo) — which is the one thing we actually need, because the rest of the workflow depends on Figma's Dev Mode specs and the Figma MCP server that Claude Code reads in Stage 5. **UXMagic is the exception:** it runs as a Figma plugin and generates the design *directly into your Figma file as editable layers*, for free. There's no separate export step to get paywalled — the AI output lands in Figma natively. One free tool gives us both the AI design step and the editable handoff.
>
> **Heads up on credits:** UXMagic's free tier is **30 one-time credits** (no monthly reset, no card required). Each generation/refinement spends credits, so get your prompt right up front and refine sparingly — you have plenty for one screen, but don't burn them on trial-and-error.

### What to do

**Part A — Generate the design with UXMagic, inside Figma**

1. In Figma, click **Design** to create a new design file and name it `Crypto Dashboard`.

![New design file](images/figma-design.png)

2. Add the **UXMagic AI UI Generator** plugin from Figma's Community. Open the main menu → **Plugins** → **Manage plugins...**, then search "UXMagic".

![Manage plugins](images/figma-manage-plugins.png)

 Click **Save** to add it to your plugins. Then launch it from the main menu → **Plugins** → **UXMagic**. Sign in / connect your UXMagic account when prompted — this is where the 30 free credits live.

3. In the UXMagic prompt box, enter:

```
A dark-themed cryptocurrency dashboard. Left sidebar with a list of coins
(name, icon, current price, 24h change percentage). Main area with a selected
coin's price chart (line chart, last 24 hours). Top bar showing last updated
timestamp. Clean, minimal, data-focused. Use a dark navy background.
```

4. Generate. UXMagic builds the screen straight onto your Figma canvas as editable layers — frames, text, and components, with Auto Layout already applied.

5. Review what it produced — it won't be perfect, but it gives you a solid skeleton. Expect it to **over-deliver**: AI generators tend to add plausible-looking extras (order books, trade feeds, a dozen coins) that aren't in our PRD and aren't backed by our CoinGecko proxy. That's normal — the AI optimises for a convincing dashboard, not for your scope.

**Part B — Refine to scope (still AI)**

6. Bring the design back in scope with a follow-up prompt — in plain language, no manual layer-pushing. For example:

```
Remove any order book or recent-trades panels. Show only these four coins
in the sidebar: BTC, ETH, SOL, AVAX. Make the 24h change green for positive
and red for negative. The chart should cover the last 24 hours.
```

 The design that goes to Claude Code should describe only what you're actually building — nothing more. (If a small tweak is faster to do by hand in Figma than to spend a credit on, just do it directly; the layers are fully editable.)

**Part C — Prepare for handoff in Figma**

7. Define your design tokens (colours, type scale) as **Figma Variables**. At minimum:
   - `color/background/primary` — dark navy
   - `color/text/primary` — white
   - `color/accent` — green for positive price movement, red for negative
   - `typography/body` and `typography/label`

8. Switch to **Dev Mode** (top right). Verify that every component has clean, accurate specs. This is what Claude Code will read.

9. Install the **Figma MCP server** from Figma's plugin marketplace. This gives Claude Code direct read access to your design file.

> **Key Figma feature:** Dev Mode + Figma MCP means Claude Code reads your component specs directly. You are not copy-pasting anything into Claude. The design system is the handoff — and because UXMagic generated straight into Figma, there was never a separate export to pay for.

---

## Stage 3 — Planning (Linear)

**Goal:** Break the PRD into a small, sprint-ready backlog.

### What to do

1. Create a new Linear project: `Crypto Dashboard`
2. Create one Epic: `Live Crypto Dashboard MVP`
3. Under the epic, use Linear's AI to generate tickets. Open the epic and click **Generate Issues**, pasting in your Notion PRD.
4. You should get approximately:

   - `[BE] Set up FastAPI project structure and CoinGecko proxy endpoint`
   - `[BE] Implement WebSocket endpoint for real-time price streaming`
   - `[FE] Scaffold React project with shadcn/ui and Recharts`
   - `[FE] Build coin list sidebar component`
   - `[FE] Build price chart component with live WebSocket data`
   - `[FE] Wire components together and connect to backend`

5. Review and adjust. Each ticket should have a clear, one-sentence description. That description is the prompt Claude Code will eventually receive.

> **Worth noting:** Linear's AI generates tickets; CodeRabbit's Issue Planner (next stage) turns those tickets into a detailed coding plan. These are different, complementary things.

---

## Stage 4 — Pre-Build Coding Plan (CodeRabbit Issue Planner)

**Goal:** Before writing a single line of code, generate a structured plan — which files to create, in what order, and why.

### What to do

1. Connect CodeRabbit to your GitHub repo and your Linear project (Settings → Integrations in CodeRabbit)
2. Open the first backend ticket in Linear: `[BE] Set up FastAPI project structure and CoinGecko proxy endpoint`
3. Click the **CodeRabbit** button on the ticket (appears once integrated)
4. CodeRabbit Issue Planner analyses the ticket and generates a **Coding Plan** — a structured breakdown of:
   - Which files to create or modify
   - What each file should contain
   - The order of operations
   - Any relevant existing code to be aware of (none yet, but this matters on a real project)

5. Review the plan. If anything looks wrong, edit the ticket description and regenerate. **This is the review moment for the plan, not the code.**

6. Repeat for the WebSocket ticket.

> **Why this step exists:** Planning is now the bottleneck, not coding. CodeRabbit Issue Planner ensures Claude Code receives a precise specification rather than a vague instruction. It eliminates rework.

---

## Stage 5 — Development (Claude Code)

**Goal:** Build the backend and frontend, ticket by ticket, with Claude Code holding full project context throughout.

### 5a — Project Initialisation

Create your project directory and initialise Claude Code:

```bash
mkdir crypto-dashboard && cd crypto-dashboard
git init
claude
```

Once inside Claude Code, run:

```
/init
```

This creates your `CLAUDE.md` file — the project memory that persists across every session. Claude Code will prompt you with questions about the project. Give it the following information when asked:

```
Project: Live Crypto Dashboard
Backend: Python / FastAPI, located in /backend
Frontend: React + TypeScript + shadcn/ui + Recharts, located in /frontend
External API: CoinGecko (free tier, API key in .env as COINGECKO_API_KEY)
Real-time: WebSockets via FastAPI's built-in WebSocket support
No database. No auth.
Python style: ruff for linting, type hints everywhere, Pydantic models for all API shapes
React style: functional components only, TypeScript strict mode, Tailwind for styling
Never commit .env files. Always run ruff after editing Python files.
```

Then add **Hooks** to enforce the non-negotiables. Tell Claude Code:

```
Add a PostToolUse hook that runs `ruff check --fix` on any Python file after
it is edited. Add a PreToolUse hook that blocks any `git push --force` command.
```

> **Why hooks matter:** Instructions in CLAUDE.md are advisory — followed ~80% of the time. Hooks are deterministic. Ruff runs every time, no exceptions.

### 5b — Connect MCP Servers

Still inside Claude Code, connect your context sources:

```
Connect the Figma MCP server. My Figma file is called "Crypto Dashboard".
Connect the Linear MCP server. My project is called "Crypto Dashboard".
```

Verify both connections with:

```
/mcp
```

You should see tool counts for both servers. Claude Code can now read your design specs and your ticket context directly — without you copying anything manually.

### 5c — Backend: FastAPI Proxy + WebSocket

Tell Claude Code:

```
Pick up the Linear ticket "[BE] Set up FastAPI project structure and
CoinGecko proxy endpoint". Use the CodeRabbit coding plan attached to it
as your implementation guide. Set up the FastAPI project in /backend.
Use Pydantic models for all response shapes. Store the CoinGecko API key
in a .env file and load it with python-dotenv. The proxy endpoint should
return current prices for BTC, ETH, SOL, and BNB.
```

Review what it produces. When satisfied, give it the second ticket:

```
Pick up the Linear ticket "[BE] Implement WebSocket endpoint for real-time
price streaming". The WebSocket should poll CoinGecko every 5 seconds and
broadcast price updates to all connected clients. Reuse the Pydantic models
from the proxy endpoint.
```

> **Test the backend before touching the frontend.** Tell Claude Code:
```
Start the FastAPI server and confirm the WebSocket endpoint is broadcasting
updates. Show me the output.
```

### 5d — Frontend: React + shadcn/ui + Recharts

Now use Claude Code's **subagent** capability to work on components in parallel. Tell it:

```
I want to build the frontend using two subagents working in parallel.
Subagent 1: Read the Figma design file and build the coin list sidebar
component. Use shadcn/ui primitives. Match the design tokens exactly.
Subagent 2: Build the price chart component using Recharts. It should
accept a coin symbol as a prop and display a line chart of the last
24 hours of price data (mock data for now, we'll wire it to the
WebSocket in the next step).
Use Agent View to show me both agents working.
```

> **Agent View** (new in 2026) shows both subagents' status in one CLI view. You can peek at progress without interrupting either agent.

Once both components are built, bring the work back together:

```
Pick up the Linear ticket "[FE] Wire components together and connect
to backend". Connect the WebSocket hook to the coin list and chart
components. Replace the mock chart data with live WebSocket data.
The selected coin in the sidebar should drive which coin's chart is displayed.
```

### 5e — Pre-PR Review

Before opening a PR, use Claude Code's built-in review:

```
/review
```

Then:

```
/security-review
```

Address anything flagged — particularly any hardcoded values, missing error handling on the WebSocket, or type errors.

---

## Stage 6 — Code Review (CodeRabbit)

**Goal:** Every PR gets reviewed. No exceptions.

### What to do

1. Push your branch to GitHub:

```bash
git checkout -b feature/live-dashboard
git add .
git commit -m "feat: live crypto dashboard — backend + frontend"
git push origin feature/live-dashboard
```

2. Open a Pull Request on GitHub.

3. CodeRabbit activates automatically within seconds. It will post a structured review covering:
   - Logic and correctness issues
   - Security flags (TruffleHog scans for any accidentally committed secrets)
   - Python quality via Ruff/Pylint
   - TypeScript/React quality via ESLint/Biome
   - Missing error handling
   - WebSocket edge cases

4. **Read every comment.** Some will be noise — dismiss those. Others will be real. For anything you want to discuss, reply directly in the PR thread — CodeRabbit supports natural language back-and-forth:

```
@coderabbitai Can you explain why you flagged the WebSocket reconnection
logic? Is this a real issue for this use case?
```

5. Fix what matters. Push the fixes. CodeRabbit re-reviews automatically.

6. Merge when clean.

> **The point of this step for the tutorial:** CodeRabbit caught things. That's the demonstration. AI-generated code still benefits from AI-powered review — and the combination is faster than either human-only or no-review approaches.

---

## Stage 7 — Deploy (Vercel)

**Goal:** From merge to live URL in under two minutes.

### What to do

1. Go to [vercel.com](https://vercel.com) → New Project → Import your GitHub repo
2. Configure:
   - **Framework:** Vite (React)
   - **Root directory:** `frontend`
   - **Build command:** `npm run build`
   - **Output directory:** `dist`
3. Add your environment variable: `COINGECKO_API_KEY`
4. Deploy

For the backend, use **Vercel Serverless Functions** or deploy to [Railway](https://railway.app) (free tier) — Railway handles FastAPI with zero configuration.

5. Update the frontend's WebSocket URL to point to your deployed backend.
6. Push — Vercel redeploys automatically.

You now have a live URL. Prices are updating in real time.

---

## What Just Happened

| Stage | Time (approx) | AI doing the work | You doing the work |
|-------|--------------|-------------------|-------------------|
| Brief → PRD | 10 mins | Notion AI structures it | You define scope |
| UI Design | 20 mins | UXMagic generates layout straight into Figma | You steer scope, set tokens in Figma |
| Tickets | 10 mins | Linear AI writes them | You review and approve |
| Coding Plan | 5 mins | CodeRabbit Issue Planner | You verify intent |
| Backend build | 20 mins | Claude Code implements it | You review the shape |
| Frontend build | 25 mins | Claude Code reads Figma, builds components | You review and iterate |
| PR Review | 10 mins | CodeRabbit flags issues | You decide what to fix |
| Deploy | 5 mins | Vercel handles everything | You click merge |

**Total: ~105 minutes** from blank page to live, reviewed, deployed product.

---

## The Features That Made This Fast

These aren't incidental — they are the workflow:

- **Figma MCP → Claude Code:** No manual spec translation. Claude reads the design file directly.
- **Linear MCP → Claude Code:** No copy-pasting ticket descriptions. Claude reads the ticket directly.
- **CodeRabbit Issue Planner:** Planning happens before coding, not during. Rework goes down.
- **Claude Code Subagents + Agent View:** Backend and frontend components built in parallel, with live status visible in one view.
- **Claude Code Hooks:** Ruff runs on every Python file edit, deterministically. Code quality is enforced, not requested.
- **CLAUDE.md:** Project context survives every session restart. You explain the architecture once.
- **CodeRabbit PR Review:** AI-generated code gets AI-reviewed. The human reviews the delta, not the full diff.

---

## Taking This Further (What You'd Add in a Real Team)

These were deliberately left out to keep the tutorial focused. In a real team:

- **Auth:** Add FastAPI JWT auth and a login screen
- **Database:** Replace the stateless backend with Postgres for price history
- **Testing:** Ask Claude Code to write pytest tests for the backend and Vitest tests for the React components — `/review` will remind you if coverage is low
- **CI:** Add a GitHub Actions workflow for lint + test on every PR
- **Multiple environments:** Vercel handles preview → staging → production automatically

---

*Tutorial built to demonstrate AI workflow velocity for engineering teams. Every tool choice is production-grade and used in serious companies today.*
