<!-- trdp30/trdp30 — GitHub profile README -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0A84FF,100:64D2FF&text=Software%20Architect%20%7C%20Founding%20Engineer&fontColor=F5F5F7&fontSize=38&fontAlignY=40&desc=Hands-on%20across%20the%20full%20stack%20%E2%80%94%20Harness%20and%20Software-Factory%20Engineer&descSize=17&descAlignY=59&animation=fadeIn" alt="Software Architect · Founding Engineer · Harness & Software-Factory Engineer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3400&pause=1000&center=true&vCenter=true&width=860&height=40&color=64D2FF&lines=8+years+taking+products+from+sketch+to+production;Harness+engineer+%E2%80%94+I+build+the+guards+that+catch+the+bugs;Turning+human+engineering+hours+into+an+AI+software+factory;React+%C2%B7+React+Native+%C2%B7+Node.js+%C2%B7+TypeScript+%C2%B7+GraphQL+%C2%B7+MCP" alt="rotating taglines" />

**I design large systems, write the code that ships them, and build the harnesses that keep them honest.**

<p>
  <a href="https://linkedin.com/in/trideep-das-817962133"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="http://profile.trideep.co.in/"><img src="https://img.shields.io/badge/Portfolio-0B1120?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://localityai.in/"><img src="https://img.shields.io/badge/LocalityAI-059669?style=for-the-badge&logo=googleplay&logoColor=white" alt="LocalityAI"/></a>
  <a href="https://medium.com/@trdp30"><img src="https://img.shields.io/badge/Writing-111827?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/></a>
  <a href="mailto:trdp30@gmail.com"><img src="https://img.shields.io/badge/Email-B91C1C?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

</div>

---

### Who I am

I'm a **software architect with 8 years of hands-on engineering** — the kind who draws the system on the whiteboard *and* writes the code that ships it. I take products from a blank sketch to a live service, lead the engineers building them, and stay on the hook for them in production: monitoring, incident triage, and the next release.

- **Architecture with my hands on the keyboard.** I design distributed, multi-tenant systems and build them myself — front-end, back-end, mobile, data, and infrastructure — rather than hand a diagram to someone else.
- **Sketch → production, at scale.** I've built and maintained a company's **largest flagship codebase** serving **thousands of concurrent users**, and now run a production platform spanning a mobile app, a federated web super-app, and 10+ services.
- **Fluent in large, unfamiliar codebases.** I trace a single request browser → front-end state → API contract → service → database → external integration to find the *real* cause — not the symptom.
- **Security is part of the design, not a patch.** OAuth 2.1 / OIDC, per-tenant row-level isolation, input validation at every boundary, CSP/rate-limiting, secrets management, and hardening against OWASP-class issues.
- **AI-native by practice.** I also built *with* LLMs and build the *platforms* that run them — MCP tool ecosystems, agentic servers, RAG — behind an AI-assisted review pipeline I engineered myself.
- **I turn human hours into a software factory.** I treat my own pipeline as a product: custom harnesses, skills, hooks, guards and review loops let a small team (or one engineer + agents) ship like a large one — **more throughput, less manual intervention, fewer tokens per change.**

<table>
<tr>
<td><b>Now</b></td>
<td><b>Veerluit · LocalityAI</b> — Founder &amp; Architect &nbsp;<sub>(Jun 2026 – present)</sub><br/><sub>Founded the company; built an AI-native, multi-tenant marketplace SaaS solo, end-to-end.</sub></td>
</tr>
<tr>
<td><b>Before</b></td>
<td><b>Talview</b> — Associate Engineer → <b>Staff Software Engineer</b> &nbsp;<sub>(Jun 2018 – May 2026)</sub><br/><sub>Owned the flagship codebase; led a remote team of 7–10; fully distributed, global.</sub></td>
</tr>
</table>

---

### What I'm building — LocalityAI

An **AI-native, multi-tenant marketplace SaaS** I founded and built **solo, end-to-end** — product, architecture, mobile, web, backend, and infrastructure. One platform, a 46-type business taxonomy (clinics, ecommerce, car care, rentals, parlors, dairy), discoverable and bookable by conversation.

```mermaid
flowchart LR
  subgraph C[Clients]
    RN["React Native app<br/>React 19 · RN 0.84"]
    WEB["Module-Federation<br/>web super-app"]
    MCP["MCP clients<br/>Claude · ChatGPT · Gemini"]
  end
  subgraph O[API &amp; Orchestration]
    DDN["Hasura DDN supergraph<br/>387 models · REST + GraphQL"]
    AG["Agentic LLM server<br/>47-tool catalog · streaming SSE"]
  end
  subgraph S[10+ Cloud Run microservices · GCP]
    SVC["Auth + webhook · Payments (Razorpay)<br/>Commission / payout · Feature-flags / quota"]
  end
  subgraph D[Data]
    PG[("Neon PostgreSQL<br/>Prisma · row-level isolation")]
    EXT["PostGIS geospatial · pgvector (RAG)"]
  end
  RN --> DDN
  WEB --> DDN
  MCP --> DDN
  MCP --> AG
  DDN --> SVC
  AG --> SVC
  SVC --> PG
  AG --> EXT
  SVC --> EXT
```

**Engineering highlights**

- **387-model Hasura DDN supergraph** over Neon PostgreSQL + Prisma with strict **per-tenant row-level isolation**, exposing REST + GraphQL to every client.
- **10+ containerized microservices** on Google Cloud Run — Firebase auth + Hasura webhook, Razorpay payments (Fastify), a tiered commission/payout engine, and a Pub/Sub-driven feature-flag & quota service.
- **MCP tool ecosystem** — reusable, Zod-validated tool libraries (tenant: 16 tools incl. 8 geospatial; clinic: 13; ecommerce) with **240+ tests per library**, aggregated behind a JSON-RPC 2.0 host server (HTTP/SSE).
- **Agentic Claude chat server** (Hono) — a **47-tool** catalog, multi-step tool-use, streaming SSE, per-user isolation via Firebase JWT → Hasura; Zod at every tool boundary so a hallucinated field is a typed rejection, not a bad query.
- **Geospatial discovery engine** — PostGIS radius / bounding-box search with progressive-radius expansion (5→7→10→20 km) and multi-provider geocoding fallback (Nominatim → Google → Mapbox).
- **React Native app live on Google Play** — React 19, Reanimated, native maps & geolocation, real-time `graphql-ws` subscriptions, Firebase + Google auth, native Kotlin modules.
- **Production LLM stack** — RAG over pgvector, semantic caching, episodic memory, prompt versioning, PII guardrails, budget control, and human-in-the-loop telemetry.

---

### Signature engineering

| | |
|---|---|
| **Framework translation at scale** | Led Talview's **Ember.js → React micro-frontend** migration (Module Federation / Rspack, Nx) as an incremental *strangler* while the product kept shipping — **+35% delivery velocity**, both frameworks debuggable throughout. |
| **Performance architecture** | **40% faster loads** and **60% lower server load** for thousands of concurrent users via code-splitting, lazy loading, caching, memoization, and query optimization. |
| **An AI "software factory"** | Engineered an AI-assisted pipeline — harnesses, custom skills, hooks, guards, review loops — that creates, solves, and **reviews AI-generated code for correctness, performance, security & maintainability**. |
| **Quality as a system** | **85%+ test coverage**, **70% fewer production bugs**, GitHub Actions CI/CD, feature flags & staged rollouts; a clean-record app launch with zero blocker/high/medium defects and no rollbacks. |
| **Engineering leadership** | Led & mentored a remote team of **7–10 for 4+ years** while staying hands-on; code-review & design standards **adopted across 3 teams**. |

---

### The software factory — shipping more with less

I treat my development pipeline as a product. Rather than hand-review every diff, I've built an **AI-assisted "software factory"** — harnesses, custom skills, hooks, guards, validators and review loops — so the machine handles the repetitive engineering and human hours go only where judgment is needed. The outcome: **higher throughput, less manual intervention, and lower token cost per change.**

- **🎯 Design-fidelity harness** — a centralized design-token system (4px baseline, light/dark) where *every* style value comes from a token, never a hardcoded number — so **"16px in Figma" never ships as "14px in the build."** &nbsp;→&nbsp; [*The harness that catches it*](https://medium.com/@trdp30/16px-in-figma-14px-in-the-build-the-harness-that-catches-it-ca2aad3b50fe)
- **🔒 Behavior harness** — a hermetic runtime audit of every Redux slice & saga (loading flags, Sentry on every failure path, throw-safe callbacks) running hundreds of contracts in seconds, with baseline-aware results that tell *regressed* apart from *crashed* apart from *didn't-run*.
- **⚖️ Change-scoped gates** — hooks that **"spend only what a change can earn"**: a check runs only against the code a change can actually break, keeping CI time and token spend proportional to the work.
- **🤖 AI code review in the loop** — a review agent plus schema / GraphQL / architecture / phase-completion validators grade AI-generated code for correctness, performance, security and maintainability *before* it merges. &nbsp;→&nbsp; [*Closing the loop*](https://medium.com/@trdp30/closing-the-loop-7d2bfdb7180b)
- **🌳 Worktree-per-ticket** — each ticket builds in an isolated git worktree carrying its own harness, so many streams of work (and many agents) progress in parallel without colliding.

> The point isn't automation for its own sake — it's **converting manual engineering hours into a repeatable, guard-railed, low-cost pipeline** that still passes a senior engineer's bar.

---

### Technology

<div align="center">
<img src="https://skillicons.dev/icons?i=ts,js,react,nodejs,express,graphql,postgres,prisma,firebase,redux,tailwind,docker,gcp,githubactions,jest,cypress,kotlin&perline=9" alt="Core stack" />
</div>

| Area | Stack |
|---|---|
| **Languages** | TypeScript · JavaScript (ES6+) · SQL / PL·pgSQL · Kotlin (native Android) |
| **Front-end & mobile** | React 19 · React Native (0.84) · Redux Toolkit · RTK Query · React Query · Apollo Client · Reanimated · React Navigation · Tailwind · Shadcn/ui · Radix · Storybook |
| **Back-end** | Node.js · Express · Hono · Fastify · GraphQL · Hasura / Hasura DDN · Prisma · REST · JSON-RPC 2.0 · `graphql-ws` |
| **Data** | PostgreSQL (Neon) · PostGIS · pgvector · Firebase · Zod · multi-tenant row-level isolation |
| **AI / LLM** | Model Context Protocol (MCP) · Anthropic Claude · agentic tool-use · RAG + pgvector · streaming SSE |
| **Architecture** | Micro-frontends (Module Federation / Rspack · Rsbuild) · Nx monorepo · microservices · event-driven (Cloud Pub/Sub) |
| **Cloud & observability** | GCP / Cloud Run · Docker · GitHub Actions CI/CD · Sentry · OpenTelemetry |
| **Security & auth** | OAuth 2.1 / OIDC (WorkOS AuthKit) · Firebase Auth · JWT / RBAC · CSP · Helmet · rate limiting · secrets management |
| **Testing** | Jest · React Testing Library · Playwright · Cypress · Vitest · Maestro (mobile E2E) |

---

### GitHub activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=trdp30&theme=nord_dark" alt="GitHub profile summary" />

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=trdp30&theme=nord_dark" alt="Top languages by repo" />
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=trdp30&theme=nord_dark" alt="Most-used languages" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=trdp30&hide_border=true&background=2E3440&stroke=434C5E&ring=0A84FF&fire=0A84FF&currStreakNum=ECEFF4&sideNums=ECEFF4&currStreakLabel=64D2FF&sideLabels=88C0D0&dates=81A1C1&dayLabels=88C0D0" alt="GitHub streak" />

<sub><i>Consistency over targets — the contribution graph is just what focused, disciplined engineering looks like, added up.</i></sub>

</div>

---

<div align="center">

### Let's talk architecture

I work **100% remote** across global / EU time zones and enjoy conversations on system design, AI-native product engineering, and zero-to-one builds.

<a href="https://linkedin.com/in/trideep-das-817962133"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="http://profile.trideep.co.in/"><img src="https://img.shields.io/badge/Portfolio-0B1120?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://localityai.in/"><img src="https://img.shields.io/badge/Try%20LocalityAI-059669?style=for-the-badge&logo=googleplay&logoColor=white"/></a>
<a href="mailto:trdp30@gmail.com"><img src="https://img.shields.io/badge/Email-B91C1C?style=for-the-badge&logo=gmail&logoColor=white"/></a>

<sub>Bengaluru, India 🇮🇳 · MCA, Sikkim Manipal Institute of Technology</sub>

</div>
