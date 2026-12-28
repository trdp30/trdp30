<!-- trdp30/trdp30 — GitHub profile README -->

<div align="center">

<img src="./assets/hero.svg" alt="Software Architect // Founding Engineer" width="880" />

<p>
  <a href="https://linkedin.com/in/trideep-das-817962133"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="http://profile.trideep.co.in/"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://localityai.in/"><img src="https://img.shields.io/badge/LocalityAI-0D1117?style=flat-square&logo=googleplay&logoColor=39C5CF" alt="LocalityAI"/></a>
  <a href="https://medium.com/@trdp30"><img src="https://img.shields.io/badge/Writing-0D1117?style=flat-square&logo=medium&logoColor=white" alt="Writing"/></a>
  <a href="mailto:trdp30@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

</div>

## `whoami`

I'm a software architect with 8 years of hands-on engineering. I draw the system on the whiteboard and I write the code that ships it. I take products from a blank sketch to a live service, lead the engineers building them, and stay on the hook for them in production: monitoring, incident triage, and the next release.

- **Architecture with my hands on the keyboard.** I design distributed, multi-tenant systems and build them myself across front-end, back-end, mobile, data, and infrastructure.
- **Sketch to production, at scale.** I built and maintained a company's largest flagship codebase serving thousands of concurrent users, and now run a production platform spanning a mobile app, a federated web super-app, and 10+ services.
- **Fluent in large, unfamiliar codebases.** I trace one request from the browser through front-end state, API contracts, services, the database, and external integrations to find the real cause, not the symptom.
- **Security is part of the design.** OAuth 2.1 / OIDC, per-tenant row-level isolation, validation at every boundary, CSP, rate limiting, secrets management, hardening against OWASP-class issues.
- **I built the factory, not just the product.** Custom harnesses, skills, hooks, guards, and review loops let a small team (or one engineer plus agents) ship like a large one, with less manual work and lower cost per change.

| | |
|---|---|
| **Now** | **Veerluit · LocalityAI** — Founder & Architect <sub>(Jun 2026 – present)</sub>. Founded the company; built an AI-native, multi-tenant marketplace SaaS solo, end to end. |
| **Before** | **Talview** — Associate Engineer to **Staff Software Engineer** <sub>(Jun 2018 – May 2026)</sub>. Owned the flagship codebase; led a remote team of 7–10; fully distributed, global. |

## System architecture

<div align="center">
<img src="./assets/architecture.svg" alt="System architecture: Clients, API + Agents, Services, Data" width="420" />
</div>

LocalityAI is an AI-native, multi-tenant marketplace SaaS I founded and built solo. One platform, a 46-type business taxonomy (clinics, ecommerce, car care, rentals, parlors, dairy), discoverable and bookable by conversation.

- **387-model Hasura DDN supergraph** over Neon PostgreSQL + Prisma, strict per-tenant row-level isolation, REST + GraphQL to every client.
- **10+ Cloud Run microservices**: Firebase auth + Hasura webhook, Razorpay payments (Fastify), a tiered commission/payout engine, a Pub/Sub feature-flag and quota service.
- **MCP tool ecosystem**: reusable, Zod-validated tool libraries (tenant 16 tools incl. 8 geospatial; clinic 13; ecommerce) with 240+ tests per library, aggregated behind a JSON-RPC 2.0 host server.
- **Agentic Claude chat server** (Hono): a 47-tool catalog, multi-step tool-use, streaming SSE, per-user isolation via Firebase JWT into Hasura. Zod at every tool boundary, so a hallucinated field is a typed rejection, not a bad query.
- **Geospatial discovery**: PostGIS radius and bounding-box search, progressive radius (5→7→10→20 km), multi-provider geocoding fallback (Nominatim, Google, Mapbox).
- **React Native app on Google Play**: React 19, Reanimated, native maps and geolocation, real-time `graphql-ws`, Firebase + Google auth, native Kotlin modules.

<details>
<summary><b>Data-flow diagram</b></summary>

```mermaid
flowchart LR
  RN["React Native app"] --> DDN["Hasura DDN · 387 models"]
  WEB["MF web super-app"] --> DDN
  MCP["MCP clients"] --> DDN
  MCP --> AG["Agentic LLM server · 47 tools"]
  DDN --> SVC["10+ Cloud Run services"]
  AG --> SVC
  SVC --> PG[("Neon PostgreSQL · row-level isolation")]
  AG --> VEC[("pgvector · PostGIS")]
  SVC --> VEC
```
</details>

## The software factory

I treat my development pipeline as a product. Rather than hand-review every diff, I built an AI-assisted pipeline (harnesses, custom skills, hooks, guards, validators, review loops) so the machine handles the repetitive engineering and human hours go where judgment is needed. The result is higher throughput, less manual intervention, and lower token cost per change.

- **Design-fidelity harness**: a design-token system (4px baseline, light/dark) where every style value comes from a token, never a hardcoded number, so "16px in Figma" never ships as "14px in the build." &nbsp;→&nbsp; [*The harness that catches it*](https://medium.com/@trdp30/16px-in-figma-14px-in-the-build-the-harness-that-catches-it-ca2aad3b50fe)
- **Behavior harness**: a hermetic runtime audit of every Redux slice and saga (loading flags, Sentry on every failure path, throw-safe callbacks), hundreds of contracts in seconds, with results that tell *regressed* apart from *crashed* apart from *did not run*.
- **Change-scoped gates**: hooks that spend only what a change can earn, so CI time and token cost stay proportional to what a change can break.
- **AI review in the loop**: a review agent plus schema, GraphQL, architecture, and phase-completion validators grade AI-generated code before it merges. &nbsp;→&nbsp; [*Closing the loop*](https://medium.com/@trdp30/closing-the-loop-7d2bfdb7180b)

<div align="center">
<img src="./assets/metrics.svg" alt="Factory metrics" width="860" />
</div>

## Stack

<div align="center">
<img src="https://skillicons.dev/icons?i=ts,js,react,nodejs,express,graphql,postgres,prisma,firebase,redux,tailwind,docker,gcp,githubactions,jest,cypress,kotlin&perline=9" alt="Core stack" />
</div>

| Area | Stack |
|---|---|
| **Languages** | TypeScript · JavaScript (ES6+) · SQL / PL·pgSQL · Kotlin (native Android) |
| **Front-end / mobile** | React 19 · React Native (0.84) · Redux Toolkit · RTK Query · React Query · Apollo · Reanimated · React Navigation · Tailwind · Shadcn/ui · Radix · Storybook |
| **Back-end** | Node.js · Express · Hono · Fastify · GraphQL · Hasura / Hasura DDN · Prisma · REST · JSON-RPC 2.0 · `graphql-ws` |
| **Data** | PostgreSQL (Neon) · PostGIS · pgvector · Firebase · Zod · row-level isolation |
| **AI / LLM** | Model Context Protocol (MCP) · Anthropic Claude · agentic tool-use · RAG + pgvector · streaming SSE |
| **Architecture** | Micro-frontends (Module Federation / Rspack · Rsbuild) · Nx monorepo · microservices · event-driven (Cloud Pub/Sub) |
| **Cloud / observability** | GCP / Cloud Run · Docker · GitHub Actions · Sentry · OpenTelemetry |
| **Security / auth** | OAuth 2.1 / OIDC (WorkOS AuthKit) · Firebase Auth · JWT / RBAC · CSP · Helmet · rate limiting |
| **Testing** | Jest · React Testing Library · Playwright · Cypress · Vitest · Maestro (mobile E2E) |

## Signal

<div align="center">

<img src="./assets/languages.svg" alt="Language footprint" width="860" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=trdp30&hide_border=true&background=0A1322&stroke=1B3A52&ring=39C5CF&fire=39C5CF&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=39C5CF&sideLabels=5E7D90&dates=5E7D90&dayLabels=5E7D90" alt="GitHub streak" />

</div>

## Contact

<div align="center">

I work 100% remote across global / EU time zones. I like talking system design, AI-native product engineering, and zero-to-one builds.

<a href="https://linkedin.com/in/trideep-das-817962133"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="http://profile.trideep.co.in/"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://localityai.in/"><img src="https://img.shields.io/badge/Try%20LocalityAI-0D1117?style=for-the-badge&logo=googleplay&logoColor=39C5CF"/></a>
<a href="mailto:trdp30@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=white"/></a>

<sub>Bengaluru, India · MCA, Sikkim Manipal Institute of Technology</sub>

</div>
