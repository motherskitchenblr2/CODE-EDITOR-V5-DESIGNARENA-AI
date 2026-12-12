# 📘 App Blueprint v2 — Mobile-First AI IDE ("Volt Code AGI")

**Status:** Approved plan — supersedes the 10-phase blueprint
**Scope:** Full-stack, repository stays on GitHub, all services on free tiers, no time limits
**Frontend + Backend hosting:** Vercel (primary) · Cloudflare (fallback)
**Data platform:** Supabase free tier (primary) · Firebase (fallback)

---

## 0. What v2 adds

The original blueprint defined the *what* (mobile IDE, agent pipeline) but left three things undecided:

| Missing piece | Resolved in |
|---|---|
| Framework choice | §1 Framework Decision |
| UI Design (screens, tokens, interaction rules) | §4 UI Design System |
| Branding color palette | §5 Color Palette |
| Architecture review of the current repo | §2 Architecture Review |
| Phased roadmap | §7 4-Phase Roadmap |

---

## 1. Framework Decision

### 1.1 Decision: **Next.js 15 (App Router) + TypeScript strict — full-stack on Vercel**

| Layer | Choice | Why |
|---|---|---|
| Framework | **Next.js 15, App Router** | One codebase = frontend + backend. Route Handlers run the AI gateway and agent orchestration server-side; Server Components cut mobile payload. Deploys to Vercel with zero config. |
| Language | **TypeScript, `strict: true`** | Already the repo standard. |
| Styling | **Tailwind CSS v4 + CSS custom-property design tokens** | Matches the current repo; tokens in §5 map 1:1 to CSS variables. |
| UI primitives | **Radix UI (headless, ARIA-complete) + shadcn-style components** | Accessibility compliance required by project rules; Radix handles focus, keyboard, and ARIA out of the box. |
| Editor | **Monaco Editor (`@monaco-editor/react`)** | The blueprint names it; the current repo doesn't have it yet (§2). |
| State/data | **TanStack Query + Supabase client** | Server-state caching, offline-friendly retries, realtime subscriptions. |
| Realtime | **Supabase Realtime (replaces Socket.io)** | Socket.io needs a long-lived server — incompatible with Vercel/Cloudflare serverless. Supabase Realtime is free-tier, managed, and already in the dependency tree. |
| Auth | **Supabase Auth** (email OTP + Google OAuth) | Free tier, mobile-friendly flows, RLS integration. |
| Database | **Supabase Postgres** | Free tier: 500 MB DB, 50k MAU auth, 5 GB egress, 2 GB storage. |
| AI gateway | **Next.js Route Handlers (Node runtime, streaming SSE)** | Keeps API keys server-only; streams agent output to the phone. |
| Hosting | **Vercel Hobby (free)** | Frontend + backend together, preview deploys per branch, deploy hooks for the Deploy agent. |
| Code storage | **GitHub repos via GitHub App / PAT** | Version control + deploy trigger, as the blueprint specifies. |
| Optional storage | **Google Drive (export/backup only)** | Demoted from "primary project storage" to optional backup — see §2. |

### 1.2 Why not the alternatives

- **Current stack (Vite SPA + Express + Socket.io):** the backend literally cannot be reached in production today — `vercel.json` builds only the static frontend, and Express/Socket.io cannot run on Vercel serverless functions. Keeping it would force a second always-on host (Railway/Fly) for one process. Next.js collapses this to one platform.
- **Cloudflare Workers (blueprint's API gateway):** viable, but Workers have CPU/duration limits and no native Node runtime, which complicates streaming long agent runs. Keep as **fallback**: Cloudflare Pages + Workers + D1/KV if Vercel quotas become a problem.
- **Firebase:** fine fallback for Auth/Firestore, but RLS-style Postgres security rules (Supabase) fit the agent/task relational schema that already exists in `database/schema.sql`.

### 1.3 Target folder structure (Next.js App Router)

```
volt-code-agi/
├── app/
│   ├── (auth)/login/                 # OTP + Google sign-in
│   ├── dashboard/                    # Home screen: provider picker, workflow mode, recent projects
│   ├── project/[id]/
│   │   ├── pipeline/                 # Agent workflow screen (core)
│   │   ├── editor/                   # Monaco
│   │   ├── preview/                  # Sandbox live preview
│   │   └── deploy/                   # Deploy panel
│   └── api/
│       ├── ai/route.ts               # Streaming AI gateway (SSE) — keys stay server-side
│       ├── agents/route.ts           # Pipeline orchestration endpoints
│       └── github/route.ts           # Repo CRUD, commits, PRs, deploy hooks
├── components/
│   ├── agents/                       # Agent cards, bubbles, approval gates
│   ├── editor/                       # Monaco wrapper (lazy-loaded, mobile-tuned)
│   ├── pipeline/                     # Progress track, mode toggle
│   ├── preview/                      # Sandboxed iframe + console relay
│   └── ui/                           # Design-system primitives (Radix-based)
├── lib/
│   ├── agents/                       # analyst, planner, refiner, pre-auditor, coder, post-auditor
│   ├── providers/                    # huggingface.ts, groq.ts, openrouter.ts
│   ├── storage/                      # github.ts, supabase-storage.ts, gdrive-export.ts
│   └── design/tokens.ts             # §5 palette as typed TS constants
├── supabase/
│   └── migrations/                   # Evolved from database/schema.sql
└── public/
    └── manifest.json                 # PWA
```

---

## 2. Architecture Review

### 2.1 Current repo state (audit)

| Area | Found | Verdict |
|---|---|---|
| Frontend | Vite + React 19 SPA, `react-router-dom`, Tailwind v4, framer-motion, lucide, highlight.js | Solid client, but no SSR/edge story and duplicative of the Next.js decision |
| Backend | Express + Socket.io, 8 agent jobs (`server/jobs/multiAgent/`), REST routes | Good logic, **wrong runtime for the target platforms** — must be ported into Route Handlers |
| Database | Supabase schema for agents/tasks/messages/vulnerabilities with RLS | ✅ Strong foundation — keep and extend |
| Auth | `@supabase/supabase-js` installed, **no auth implemented** | Gap — Phase 1 |
| AI providers | None (no HF/Groq/OpenRouter integration anywhere) | Gap — Phase 3 |
| Editor | highlight.js only; blueprint requires Monaco | Gap — Phase 2 |
| Deployment | `vercel.json` = static build only; backend unreachable | 🔴 Critical fix — resolved by §1 |
| CI | CodeQL, Scorecard, Anchore, Fortify workflows | ✅ Keep |
| Live preview | Blueprint requires sandboxed preview | Missing — Phase 2 |

### 2.2 Key corrections applied in v2

1. **Backend runtime** → Express/Socket.io logic is ported to Next.js Route Handlers; realtime moves to Supabase Realtime channels.
2. **Project storage** → GitHub is the source of truth for code; Supabase holds metadata, chat history, and agent memory; Google Drive is demoted to optional export/backup (OAuth friction on mobile made Drive-as-primary a bottleneck in the original plan).
3. **API keys** → never in the frontend; only in Vercel environment variables, consumed by server-side Route Handlers (the original plan's Cloudflare Worker role is absorbed by Next.js server code).
4. **Agent context** → each agent keeps an isolated context window (persisted in `agent_messages`), with a complexity detector so trivial requests bypass the pipeline.
5. **Preview safety** → generated apps render in a sandboxed `<iframe sandbox="allow-scripts">` with a postMessage console relay; no eval in the main app origin.

---

## 3. System Architecture (v2)

```
┌──────────────────────────────────────────────┐
│  MOBILE BROWSER (PWA, installable)           │
│  ┌────────────────────────────────────────┐  │
│  │  NEXT.JS 15 APP (Vercel)               │  │
│  │  Pipeline · Monaco · Preview · Deploy  │  │
│  │  Bottom nav: Home|Code|Agents|Files|🚀 │  │
│  └───────────────┬────────────────────────┘  │
└──────────────────┼───────────────────────────┘
                   │ HTTPS (SSE streams)
┌──────────────────▼───────────────────────────┐
│  NEXT.JS ROUTE HANDLERS (backend, serverless)│
│  /api/ai      → provider gateway, keys only  │
│  /api/agents  → pipeline orchestration       │
│  /api/github  → repos, commits, PRs, deploys │
└───────┬──────────────┬───────────────┬───────┘
        ▼              ▼               ▼
┌────────────┐ ┌──────────────┐ ┌───────────────┐
│ AI PROVIDER│ │   SUPABASE   │ │    GITHUB     │
│ picker:    │ │ Auth · RLS   │ │ Code repos    │
│ HF Pro /   │ │ Postgres     │ │ Version hist. │
│ Groq /     │ │ Realtime     │ │ Deploy hooks  │
│ OpenRouter │ │ Storage      │ │               │
└────────────┘ └──────────────┘ └───────────────┘
        optional ▼
┌───────────────────────────────────────────────┐
│ Google Drive (export/backup) · Vercel Deploy  │
└───────────────────────────────────────────────┘
```

### Agent pipeline (unchanged from blueprint, now on Route Handlers)

`Idea → 🧠 Analyst → 📋 Planner → ✍️ Refiner → 🔍 Pre-Auditor → 👨‍💻 Coder → 🔍 Post-Auditor → 👁️ Preview → 🚀 Deploy`

- 3-mode workflow toggle: **Auto / Semi-Auto (Approve|Edit gates per agent) / Manual**.
- Per-agent model assignment via the provider dropdown (Groq for speed, HF Pro for quality, OpenRouter for cost).
- Complexity detector short-circuits trivial tasks ("fix this typo") to a single agent.

---

## 4. UI Design System

### 4.1 Principles

1. **390 px first.** Every screen is designed at 390 px width, then scaled up. No hover-dependent UI anywhere.
2. **Touch targets ≥ 44×44 px** (WCAG 2.5.5), minimum 8 px spacing between adjacent targets.
3. **Thumb-zone layout:** primary actions (Send, Approve, Deploy) live in the bottom third of every screen.
4. **Navigation:** persistent bottom nav — `🏠 Home · 💻 Code · 🤖 Agents · 📁 Files · 🚀 Deploy` — plus horizontal swipe between panels.
5. **Streaming feedback:** every AI action streams token-by-token with a live status chip; the user never stares at a silent spinner.
6. **Accessibility (WCAG 2.1 AA):** all text/background pairs meet 4.5:1 (3:1 for large text), full keyboard operability, ARIA live regions for agent streaming output, `prefers-reduced-motion` honored (framer-motion animations disabled), visible focus rings using `--accent-focus`.

### 4.2 Screens

| # | Screen | Key elements |
|---|---|---|
| 1 | **Home / Dashboard** | App bar with settings · AI provider picker (HF Pro ▾ / Groq / OpenRouter) · workflow mode segmented control (● Auto ○ Semi ○ M) · recent projects list · primary **+ New Project** button |
| 2 | **Agent Pipeline** (core) | Progress track with 8 steps · active agent card with streaming output · **[Approve ✓] [Edit ✎]** gates in Semi-Auto · input bar with 🎙 voice + Send |
| 3 | **Code Editor** | File tabs · Monaco (mobile-tuned toolbar: larger font, quick-actions) · sticky bottom bar **[🤖 Ask AI] [▶ Run]** |
| 4 | **Live Preview** | Device toggle 📱/🖥 · sandboxed render area · console strip (errors surfaced in `--error` red) |
| 5 | **Deploy** | GitHub connection status · branch + target pickers · primary **🚀 Deploy Now** · last-deploy timestamp + live URL |

### 4.3 Component tokens

| Token | Value | Usage |
|---|---|---|
| Radius | 12 px (cards) / 8 px (inputs) / 999 px (pills) | Consistent rounding |
| Spacing scale | 4 / 8 / 12 / 16 / 24 / 32 px (4 px grid) | All layout gaps |
| Typography | **Inter** (UI), **JetBrains Mono** (code/terminal) | 15 px base UI, 13 px code, 22 px screen titles |
| Elevation | Glow shadows driven by accent color (see §5.4) | Active cards, streaming agents, primary CTAs |
| Motion | 150–250 ms ease-out; `prefers-reduced-motion` → 0 ms | Panel swipes, agent status transitions |
| Focus ring | 2 px `--accent-focus` outline, 2 px offset | All interactive elements |
| Breakpoints | 390 (base) → 768 (two-pane: editor + preview) → 1280 | Mobile-first upscaling |

---

## 5. Branding Color Palette

Brand: **Volt Code AGI** — "high-voltage dark". Anchored on the existing repo identity (`#121212` charcoal + `#FF5F1F` neon orange) and unified with the banner artwork (cyan/purple accents on deep navy-black).

### 5.1 Core palette

| Role | Token | Hex | Notes |
|---|---|---|---|
| Canvas | `--bg-canvas` | `#0A0E1A` | App background (deep navy-black, from banner) |
| Surface | `--bg-surface` | `#121212` | Cards, panels, editor chrome |
| Surface raised | `--bg-surface-2` | `#1A1F2E` | Elevated cards, modals, active tabs |
| Border | `--border` | `#2A3040` | Hairlines, dividers |
| Primary accent | `--accent-primary` | `#FF5F1F` | Neon orange — CTAs, active states, cursor, progress |
| Secondary accent | `--accent-secondary` | `#00E5FF` | Cyan — links, active file tabs, streaming highlights |
| Tertiary accent | `--accent-tertiary` | `#9C27B0` | Purple — agent identities, tags, gradients with cyan |
| Text primary | `--text-primary` | `#F5F7FA` | Body text on dark surfaces |
| Text secondary | `--text-secondary` | `#9AA3B2` | Captions, placeholders, timestamps |

### 5.2 Semantic colors

| Role | Token | Hex | Usage |
|---|---|---|---|
| Success | `--success` | `#2ECC71` | Approve gates, deploy success, "no errors" |
| Warning | `--warning` | `#F1C40F` | Auditor cautions, quota notices |
| Error | `--error` | `#FF4757` | Console errors, failed audits, deploy failures |
| Info | `--info` | `#00E5FF` | Aliases secondary accent |

### 5.3 Contrast (WCAG AA verification targets)

| Pair | Ratio | Pass |
|---|---|---|
| `#F5F7FA` on `#0A0E1A` | ~16.2:1 | ✅ AA/AAA |
| `#9AA3B2` on `#121212` | ~6.3:1 | ✅ AA |
| `#FF5F1F` on `#0A0E1A` | ~6.0:1 | ✅ AA |
| `#00E5FF` on `#121212` | ~10.4:1 | ✅ AA/AAA |
| `#0A0E1A` on `#FF5F1F` (button label) | ~6.0:1 | ✅ AA |
| `#F1C40F` on `#121212` | ~9.7:1 | ✅ AA |

Never place `--text-secondary` on `--bg-surface-2` below 16 px, and never use `--accent-tertiary` (`#9C27B0`, ~3.1:1) for text under 24 px — restrict purple to decorative gradients, badges with dark text, and large headings.

### 5.4 Glow / elevation formula

The brand signature is a neon glow on interactive elements:

```css
--glow-primary:   0 0 12px rgba(255, 95, 31, 0.45);   /* orange CTAs, active agent */
--glow-secondary: 0 0 12px rgba(0, 229, 255, 0.40);   /* streaming text, active tab */
--glow-tertiary:  0 0 16px rgba(156, 39, 176, 0.35);  /* agent identity cards */
--glow-gradient:  linear-gradient(135deg, #00E5FF 0%, #9C27B0 100%); /* brand ribbon, progress track */
```

`prefers-reduced-motion: reduce` also disables glow pulse animations (breathing effect on active agents).

### 5.5 Agent identity colors

Each pipeline agent gets an identity accent for its avatar ring and progress segment (all ≥ 3:1 against `--bg-canvas`):

| Agent | Color |
|---|---|
| 🧠 Analyst | `#00E5FF` cyan |
| 📋 Planner | `#4FC3F7` light blue |
| ✍️ Refiner | `#BA68C8` light purple |
| 🔍 Pre-Auditor | `#F1C40F` warning yellow |
| 👨‍💻 Coder | `#FF5F1F` brand orange |
| 🔍 Post-Auditor | `#FFB74D` amber |
| 👁️ Preview | `#81C784` green |
| 🚀 Deploy | `#2ECC71` success green |

---

## 6. Data Model (extends `database/schema.sql`)

Existing tables kept: `agents`, `tasks`, `agent_messages`, `collaborations`, `vulnerabilities` (with RLS).

New tables for the IDE layer:

| Table | Purpose |
|---|---|
| `users` (via Supabase Auth) | Identity; all rows RLS-scoped to `auth.uid()` |
| `projects` | id, owner, name, github_repo, default_branch, provider, workflow_mode |
| `project_files` | Virtual FS index: path, language, github_sha, updated_at |
| `pipeline_runs` | One row per idea → tracks agent steps, statuses, approvals |
| `pipeline_steps` | agent, status, model, input/output refs, approved_by, edits |
| `settings` | Per-user provider keys *references* only (keys live in Vercel env / Supabase Vault, never in table rows) |
| `deployments` | repo, branch, commit_sha, platform, status, live_url |

---

## 7. Development Roadmap — 4 Phases

Rules: no time limits; every phase ends with something usable deployed on its free-tier platform; repository stays on GitHub; each phase merges to `main` through a PR with CI green (CodeQL/Scorecard already configured).

### Phase 1 — Foundation, Auth & App Shell

**Goal:** log in on the phone and see a branded, installable dashboard.

**Build:**
1. Scaffold Next.js 15 + TS strict; port Vite SPA screens incrementally; Tailwind v4 + design tokens from §5 (`lib/design/tokens.ts`).
2. Supabase project setup: Auth (email OTP + Google), RLS enabled, migrate `database/schema.sql` + new tables from §6.
3. App shell: bottom nav (5 tabs), swipe panels, dashboard with provider picker + workflow mode toggle (UI only, state persisted per user).
4. Project CRUD (`projects` table) + "New Project" flow.
5. PWA baseline: `manifest.json`, icons, install prompt.
6. Deploy: Vercel project connected to this repo, preview deploys per PR, production on `main`.

**Ships:** working login → dashboard → create/open projects, deployed at a Vercel URL, installable on the phone.

**Exit criteria:** auth-protected routes; RLS verified; Lighthouse mobile ≥ 90 for accessibility; bottom nav usable one-handed at 390 px; CI green.

### Phase 2 — Code Editor, Files & Live Preview

**Goal:** write and run code from the phone.

**Build:**
1. Monaco integration (`@monaco-editor/react`, lazy-loaded, mobile-tuned font/toolbar, tabbed files).
2. Virtual file system: `project_files` table + GitHub as source of truth (read/write files via GitHub Contents API through `/api/github`).
3. Live preview: sandboxed iframe renderer with console relay (postMessage → console strip), mobile/desktop viewport toggle.
4. Autosave (debounced) + file explorer panel.
5. "Run" for static/HTML-Stack projects in the sandbox; console errors styled with `--error`.

**Ships:** edit code, save to GitHub, hit ▶ Run and see the app render inside the IDE.

**Exit criteria:** file open/edit/save round-trip against a real GitHub repo; preview never touches the main origin (sandbox verified); editor usable at 390 px with 44 px toolbar targets.

### Phase 3 — AI Core & Agent Pipeline

**Goal:** describe an idea; the agent team plans, audits, and writes code.

**Build:**
1. Provider gateway in `/api/ai`: server-side adapters for Hugging Face Pro, Groq, OpenRouter; SSE streaming; per-session/per-agent model picker; keys only in Vercel env vars.
2. Agent library (`lib/agents/`): Analyst, Planner, Refiner, Pre-Auditor, Coder, Post-Auditor — isolated context windows persisted to `agent_messages`.
3. Pipeline orchestrator in `/api/agents`: sequential flow, complexity detector for trivial tasks, 3-mode toggle (Auto / Semi-Auto with Approve|Edit gates / Manual per-agent trigger).
4. Pipeline screen: progress track with per-agent identity colors (§5.5), streaming output cards, approval gates.
5. Coder writes into the Phase 2 file system; Post-Auditor review + one auto-fix loop.

**Ships:** full idea → plan → audited code → files updated in the editor, with human gates in Semi-Auto.

**Exit criteria:** streaming works end-to-end on mobile; switching providers mid-session works; no key ever reaches the client bundle (verified by inspecting built assets); Semi-Auto blocks progression until Approve/Edit.

### Phase 4 — Deploy, Polish & PWA Completion

**Goal:** push, deploy, and live entirely from the phone.

**Build:**
1. GitHub integration completion: commit/PR flows, branch picker, PR Agent tasks mapped to real GitHub API calls.
2. Deploy agent: one-click deploy via Vercel Deploy Hooks (target: the user's own project), deployment rows in `deployments`, live URL + status on the Deploy screen; Cloudflare Pages as an alternate target.
3. Auto-fix loop: Post-Auditor failures feed back to Coder automatically in Auto mode (bounded retries).
4. Voice input (Web Speech API) on pipeline + editor input bars.
5. Mobile UX polish: swipe gestures, offline shell (service worker), glow/animation polish, `prefers-reduced-motion` audit.
6. Backup/export: optional Google Drive export of project archives (demoted from primary storage per §2.2).

**Ships:** speak or type an idea → pipeline builds it → preview it → one-tap deploy to a live URL, installable PWA.

**Exit criteria:** end-to-end Auto-mode run from a fresh project to a live deployed URL; deploy history visible; PWA installable and offline shell loads; all CI/security workflows green.

### Free-tier platform map

| Concern | Primary (free tier) | Fallback |
|---|---|---|
| Frontend + backend | Vercel Hobby | Cloudflare Pages + Workers |
| Auth / DB / Realtime / Storage | Supabase Free | Firebase Spark (Auth + Firestore) |
| Code hosting & versioning | GitHub (this repo + user project repos) | — |
| AI compute | Groq free · OpenRouter free models · HF Pro (paid, optional quality tier) | — |
| Static assets / temp files | Supabase Storage (2 GB) | Cloudflare R2 (10 GB) |
| Always-on process needs | Not required (serverless architecture) | Railway free if a long-running worker is ever needed |

---

## 8. Next Steps

1. Approve framework decision (§1) and palette (§5).
2. Start **Phase 1**: scaffold Next.js, wire Supabase auth, implement the shell + tokens.
3. Keep `database/schema.sql` as the migration seed for the Supabase project.
