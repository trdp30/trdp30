<!-- trdp30/trdp30 — GitHub profile README -->

<div align="center">

<a href="https://github.com/trdp30">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3200&pause=900&center=true&vCenter=true&width=820&lines=Staff+Software+Engineer+%E2%86%92+Founder+%26+Architect;8+years+shipping+production+software+end-to-end;I+plan%2C+build%2C+and+maintain+large+codebases+from+scratch;React+%C2%B7+React+Native+%C2%B7+Node.js+%C2%B7+TypeScript+%C2%B7+GraphQL;AI-native+platforms+%C2%B7+MCP+%C2%B7+multi-tenant+SaaS" alt="Typing SVG" />
</a>

# Hi, I'm Trideep Kumar Das 👋

### Full-Stack Architect & Founding Engineer — I take ideas from zero to live product and keep them running in production.

<p>
  <a href="https://linkedin.com/in/trideep-das-817962133"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="http://profile.trideep.co.in/"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://localityai.in/"><img src="https://img.shields.io/badge/LocalityAI-10B981?style=for-the-badge&logo=googleplay&logoColor=white" alt="LocalityAI"/></a>
  <a href="https://medium.com/@trdp30"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/></a>
  <a href="mailto:trdp30@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<img src="https://komarev.com/ghpvc/?username=trdp30&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />

</div>

---

## 🧭 About me

I'm a **Staff-level software engineer turned founder** with **8 years** of building production software end-to-end — front-end, back-end, mobile, data, and infra. I don't just write features: I **architect systems from scratch, lead the people building them, and own them in production** through to monitoring, triage, and the next release.

- 🏗️ **Architect → builder → maintainer.** I design large systems, build them hands-on, and keep them healthy long after launch — the whole lifecycle, not a slice of it.
- 🧩 **At home in huge, unfamiliar codebases.** I've owned a company's largest flagship codebase and now run a multi-tenant platform spanning **tens of thousands of lines** across web, mobile, and a dozen services.
- 🐛 **Cross-stack debugger.** I trace a single request browser → front-end state → API contract → service → database → external integration to find the *real* cause.
- 🔐 **Security-minded by default.** Auth, tenant isolation, input validation, and hardening against OWASP-style issues are part of how I build, not a patch afterwards.
- 🤖 **AI-native engineering.** I build with LLMs *and* build the platforms that run them — MCP tool ecosystems, agentic servers, RAG, and an AI-assisted review pipeline.

> 💼 **Talview** (Jun 2018 – May 2026): associate engineer → **Staff Software Engineer**, fully remote. &nbsp;·&nbsp; 🚀 **Veerluit / LocalityAI** (Jun 2026 – present): **Founder & Architect**.

---

## 🚀 What I'm building — LocalityAI ([localityai.in](https://localityai.in/))

An **AI-native, multi-tenant marketplace SaaS** I founded and **built solo, end-to-end** — product, architecture, mobile, web, backend, and infrastructure.

```
                           ┌──────────────────────────────────────────┐
  React Native app  ─────► │   Hasura DDN supergraph  (387 models)      │
  (React 19, RN 0.84)      │   REST + GraphQL  ·  graphql-ws subs       │
                           └───────────────┬────────────────────────────┘
  Module-Federation        ┌───────────────┴────────────────────────────┐
  web super-app      ─────► │  10+ Cloud Run microservices (GCP)          │
  (ecommerce · car-care ·   │  auth · payments (Razorpay) · commissions · │
   rental-hub · payment)    │  feature-flags/quota · LLM/agentic server   │
                           └───────────────┬────────────────────────────┘
  MCP clients        ─────► │  Neon PostgreSQL + Prisma  ·  pgvector      │
  (Claude/ChatGPT/Gemini)  │  PostGIS geospatial  ·  row-level isolation │
                           └──────────────────────────────────────────┘
```

**Highlights**
- 🗺️ **387-model Hasura DDN supergraph** over Neon PostgreSQL + Prisma with strict **per-tenant row-level isolation**, exposing REST + GraphQL to every client.
- ☁️ **10+ containerized microservices** on Google Cloud Run — Firebase auth + Hasura webhook, Razorpay payments (Fastify), a tiered commission/payout engine, and a Pub/Sub-driven feature-flag & quota service.
- 🧠 **MCP tool ecosystem** — reusable, Zod-validated tool libraries (tenant: 16 tools incl. 8 geospatial; clinic: 13; ecommerce) with **240+ tests per library**, plus a **host-aggregator** (JSON-RPC 2.0 over HTTP/SSE) composing them into one endpoint.
- 💬 **Agentic Claude chat server** (Hono) with a **47-tool** catalog, multi-step tool-use, streaming SSE, and per-user isolation via Firebase JWT → Hasura.
- 📍 **Geospatial discovery engine** — PostGIS radius / bounding-box search with progressive-radius expansion (5→7→10→20 km) and multi-provider geocoding fallback (Nominatim → Google → Mapbox).
- 📱 **React Native app live on Google Play** — React 19, Reanimated, native maps & geolocation, real-time `graphql-ws` subscriptions, Firebase + Google auth, native Kotlin modules.
- 🧱 **Module-Federation web super-app** (Rsbuild) federating domain remotes: ecommerce, car care, rental hub, payment.
- 🌐 **Universal multi-tenant model** — a 46-type taxonomy (9 roots + 37 subtypes: clinics, ecommerce, car care, rentals, parlors, dairy).

---

## 🏛️ Signature engineering

| | |
|---|---|
| **🔄 Framework translation at scale** | Led Talview's **Ember.js → React micro-frontend** migration (Module Federation / Rspack, Nx) as an incremental *strangler* while the product kept shipping — **+35% velocity**, both frameworks debuggable throughout. |
| **⚡ Performance architecture** | **40% faster loads** and **60% lower server load** for thousands of concurrent users via code-splitting, lazy loading, caching, memoization, and query optimization. |
| **🏭 AI "software factory"** | Built an AI-assisted pipeline — harnesses, custom skills, hooks, guards, review loops — that creates, solves, and **reviews AI-generated code for correctness, performance, security & maintainability**. |
| **✅ Quality discipline** | **85%+ test coverage**, **70% fewer production bugs**, GitHub Actions CI/CD, feature flags & staged rollouts; a clean-record app launch with zero blocker/high/medium defects and no rollbacks. |
| **👥 Engineering leadership** | Led & mentored a remote team of **7–10 for 4+ years** while staying hands-on; code-review & design standards **adopted across 3 teams**; **5,590 GitHub contributions in 2024** (highest in the org). |

---

## 🛠️ Tech arsenal

**Languages**
<p>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/SQL%20/%20PL%E2%80%A2pgSQL-336791?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>
</p>

**Front-End & Mobile**
<p>
<img src="https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Redux%20Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white"/>
<img src="https://img.shields.io/badge/React%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white"/>
<img src="https://img.shields.io/badge/Apollo%20Client-311C87?style=flat-square&logo=apollographql&logoColor=white"/>
<img src="https://img.shields.io/badge/Reanimated-001A72?style=flat-square&logo=react&logoColor=white"/>
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white"/>
</p>

**Back-End & Data**
<p>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white"/>
<img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white"/>
<img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white"/>
<img src="https://img.shields.io/badge/Hasura%20DDN-1EB4D4?style=flat-square&logo=hasura&logoColor=white"/>
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black"/>
</p>

**AI / LLM Engineering**
<p>
<img src="https://img.shields.io/badge/Model%20Context%20Protocol-6E56CF?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/Anthropic%20Claude-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/RAG%20%2B%20pgvector-4169E1?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/Agentic%20Tool--use-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/Streaming%20SSE-FF6F00?style=flat-square&logo=serverfault&logoColor=white"/>
</p>

**Architecture, Cloud & DevOps**
<p>
<img src="https://img.shields.io/badge/Micro--Frontends%20(Module%20Federation)-654FF0?style=flat-square&logo=webpack&logoColor=white"/>
<img src="https://img.shields.io/badge/Nx%20Monorepo-143055?style=flat-square&logo=nx&logoColor=white"/>
<img src="https://img.shields.io/badge/GCP%20Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Cloud%20Pub%2FSub-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white"/>
</p>

**Security & Auth**
<p>
<img src="https://img.shields.io/badge/OAuth2%20%2F%20OIDC%20(WorkOS)-6363F1?style=flat-square&logo=auth0&logoColor=white"/>
<img src="https://img.shields.io/badge/JWT%20%2F%20RBAC-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
<img src="https://img.shields.io/badge/Zod%20validation-3E67B1?style=flat-square&logo=zod&logoColor=white"/>
<img src="https://img.shields.io/badge/CSP%20%2F%20Helmet-000000?style=flat-square&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/Rate%20limiting%20%2B%20HPP-333333?style=flat-square"/>
</p>

**Testing**
<p>
<img src="https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white"/>
<img src="https://img.shields.io/badge/Testing%20Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white"/>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>
<img src="https://img.shields.io/badge/Cypress-69D3A7?style=flat-square&logo=cypress&logoColor=white"/>
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"/>
<img src="https://img.shields.io/badge/Maestro%20(mobile%20E2E)-430098?style=flat-square"/>
</p>

---

## 📊 GitHub in numbers

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=trdp30&show_icons=true&hide_border=true&count_private=true&include_all_commits=true&theme=tokyonight" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=trdp30&layout=compact&hide_border=true&langs_count=8&theme=tokyonight" alt="Top languages" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=trdp30&hide_border=true&theme=tokyonight" alt="GitHub streak" />

</div>

<div align="center">
<i>Consistency over targets — the contribution graph is just what focused, disciplined engineering looks like added up.</i>
</div>

---

## 🤝 Let's connect

I work **100% remote** across global / EU time zones and love talking architecture, AI-native product engineering, and zero-to-one builds.

<p align="center">
  <a href="https://linkedin.com/in/trideep-das-817962133"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="http://profile.trideep.co.in/"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white"/></a>
  <a href="https://localityai.in/"><img src="https://img.shields.io/badge/Try%20LocalityAI-10B981?style=for-the-badge&logo=googleplay&logoColor=white"/></a>
  <a href="mailto:trdp30@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

<div align="center"><sub>Based in Bengaluru, India 🇮🇳 · MCA, Sikkim Manipal Institute of Technology</sub></div>
