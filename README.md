<!--
  GitHub Profile README
  Repo : https://github.com/Oxgendev/Oxgendev
  File : README.md
-->

<div align="center">

# 👋 Hi, I'm Oguzhan Salih

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&center=true&vCenter=true&width=720&height=45&lines=Full-Stack+Developer;TypeScript+%C2%B7+Node.js+%C2%B7+React+%C2%B7+Next.js;Backend+engineering+%26+database+architecture;Real-time+Discord+%26+FiveM+tooling&color=58A6FF" />
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&center=true&vCenter=true&width=720&height=45&lines=Full-Stack+Developer;TypeScript+%C2%B7+Node.js+%C2%B7+React+%C2%B7+Next.js;Backend+engineering+%26+database+architecture;Real-time+Discord+%26+FiveM+tooling&color=0969DA" alt="Full-Stack Developer · TypeScript · Node.js · React · Next.js" />
</picture>

Building production systems where performance, data integrity, and long-term architecture actually matter.

📍 Open to relocation — **Sweden / EU**

<a href="https://oxchi.com"><img src="https://img.shields.io/badge/Product-OxChi-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="OxChi" /></a>
<a href="https://www.linkedin.com/in/o%C4%9Fuzhan-salih-622744374/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
<a href="mailto:brenfrank827@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<img src="https://img.shields.io/badge/Open%20to%20Work-Sweden%20%7C%20EU-2ea44f?style=for-the-badge" alt="Open to relocation" />

| 🤖 **50+** | 🌐 **24+** | 📦 **13** |
|:---:|:---:|:---:|
| active bots | servers served | products live |

<sub>Live OxChi numbers from oxchi.com, December 2026</sub>

**[Product](#-featured-product)** · **[Tech stack](#-core-tech-stack)** · **[Projects](#-selected-projects)** · **[Impact](#-measurable-impact)** · **[Contact](#-contact)**

</div>

---

## 🧑‍💻 About

I'm a Full-Stack Developer with a strong bias toward **backend engineering**, **database architecture**, and **scalable web platforms**.

I ship systems that stay reliable after launch — not demos that only look good in a screenshot. Most of my recent work lives at the intersection of **Next.js dashboards**, **Node.js APIs**, **PostgreSQL / Redis**, and **real-time Discord / FiveM tooling**.

**What I focus on**
- ⚡ Clean API & service boundaries
- 🗄️ Data safety under real traffic and failure modes
- 🧱 Latency reduction without unreadable code
- ✨ TypeScript that other engineers can maintain months later

---

## 🚀 Currently Building

| Project | What it is | Stack |
|--------|------------|--------|
| **[OxChi](https://oxchi.com)** | Discord bot commerce & ops platform — OAuth, billing, live bot control, admin RBAC | Next.js · Node.js · PostgreSQL · MongoDB · Redis · BullMQ · Discord.js |
| **bot-manager** | Bot lifecycle on Windows via PM2 (start / stop / restart / log / heartbeat) | Node.js · PM2 · Redis · WebSocket |
| **FiveM tooling** | API + Lua work for server / performance tooling | TypeScript · Lua · Redis · SQL |

> The OxChi monorepo is currently private; the product is live at **[oxchi.com](https://oxchi.com)**

---

## 🌟 Featured Product

### [OxChi](https://oxchi.com) — Discord Bot Commerce & Ops Platform

<p>
  <img src="https://img.shields.io/badge/Live-oxchi.com-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="OxChi Live" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Discord.js-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord.js" />
</p>

<p align="center">
  <a href="https://oxchi.com"><img src="https://oxchi.com/og-image.png" alt="OxChi logo" width="420" /></a>
</p>

Customers sign in with Discord, buy a package, and manage their bot from the dashboard. On the operator side, bot-manager brings PM2 processes up and down safely.

#### 🏗️ Architecture

```mermaid
flowchart LR
  C([Customer]) --> W[Next.js panel<br/>OAuth · billing · RBAC]
  W <--> P[(PostgreSQL<br/>users · bots · orders)]
  W <--> R[(Redis<br/>BullMQ · pub/sub)]
  W -->|REST| M[bot-manager<br/>Windows · PM2]
  M --> B[Customer bots<br/>Discord.js]
  B <--> D[(MongoDB<br/>tickets · stats)]
  classDef web fill:#0969da,stroke:#0969da,color:#ffffff
  classDef bot fill:#5865f2,stroke:#5865f2,color:#ffffff
  classDef data fill:#1a7f37,stroke:#1a7f37,color:#ffffff
  class W web
  class M,B bot
  class P,R,D data
```

#### ▶️ What happens when a customer presses Start

```mermaid
sequenceDiagram
  autonumber
  actor C as Customer
  participant W as Panel
  participant Q as BullMQ queue
  participant M as bot-manager
  participant B as Bot process
  C->>W: Press Start
  W->>Q: Add job (one per bot)
  Note over Q: A second click is refused<br/>while a job is running
  Q->>M: REST call from the worker
  M->>B: Start under PM2
  M-->>W: Bot status
  W-->>C: Live update over WebSocket
```

| Area | Detail |
|------|--------|
| 🔐 Auth | Discord OAuth, session cookies, ban / RBAC gates |
| 💳 Commerce | Balances, packages, Shopier payment returns |
| ⚙️ Runtime | BullMQ queues, Redis pub/sub, live CPU / RAM / log WebSocket |
| 🗄️ Data | PostgreSQL (users, bots, orders) + MongoDB (ticket stats / transcripts meta) |
| 🤖 Bot types | Ticket · Guard · Team · FiveM · Legal / Shop bot templates |

<details>
<summary><b>🤖 All 13 products</b></summary>

<br/>

| Product | What it does |
|---------|--------------|
| **[🛡️ Guard](https://oxchi.com/urunler/discord-guard-bot)** | Stops raids, restores deleted channels, takes backups |
| **[🎫 Ticket](https://oxchi.com/urunler/discord-ticket-bot)** | Support tickets inside Discord |
| **[🛒 Shop Ticket](https://oxchi.com/urunler/discord-shop-ticket-bot)** | Sales and order requests |
| **[🔨 Moderation](https://oxchi.com/urunler/discord-moderasyon-bot)** | Ban, kick, mute and logging |
| **[📝 Log](https://oxchi.com/urunler/discord-log-bot)** | Message, role and ban records |
| **[🔊 Temp Voice](https://oxchi.com/urunler/discord-temp-voice-bot)** | Voice channels created on demand |
| **[🎥 Streamer](https://oxchi.com/urunler/discord-yayinci-bot)** | Twitch, Kick and YouTube alerts |
| **[👥 Team](https://oxchi.com/urunler/discord-ekip-bot)** | Applications and team management |
| **[⏱️ Shift](https://oxchi.com/urunler/discord-legal-bot)** | Shift tracking with tickets |
| **[🎮 FiveM](https://oxchi.com/urunler/fivem-discord-bot)** | Bot pack for roleplay servers |
| **[🧱 Roblox](https://oxchi.com/urunler/roblox-discord-bot)** | Bot pack for Roblox communities |
| **[🔫 CS2 Jailbreak](https://oxchi.com/urunler/cs2-jailbreak-discord-bot)** | Jailbreak, Guard and Ticket together |
| **[🧩 Team Pack](https://oxchi.com/urunler/discord-ekip-paketi)** | Team and Guard together |

<sub>Product pages are in Turkish.</sub>

</details>

#### 🔍 Engineering details

- **No double starts:** each bot can have only one start / stop / restart job in the queue, so a double click can't launch it twice.
- **Retries with backoff:** a control job gets up to three attempts, with growing delays between them.
- **Updates keep customer settings:** new bot versions replace the code and leave the customer's values in `config.json` alone.
- **Heartbeat:** bot-manager reports to the site every two minutes, and admins are alerted when it goes quiet.
- **Raid recovery:** the guard bot finds who deleted a channel through the audit log and restores it from a saved copy.
- **Image scams:** scam screenshots contain no text to filter, so each image is turned into a small fingerprint and compared with known scams. Resized or recompressed copies still match.

---

## 🧰 Core Tech Stack

| Area | Tools |
|:-----|:------|
| 💻 **Languages** | <picture>  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,js,python,lua,cpp,c&theme=dark" />  <img src="https://skillicons.dev/icons?i=ts,js,python,lua,cpp,c&theme=light" alt="ts, js, python, lua, cpp, c" /></picture> |
| 🎨 **Frontend** | <picture>  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react,nextjs,tailwind,vue,html,css,jquery&theme=dark" />  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vue,html,css,jquery&theme=light" alt="react, nextjs, tailwind, vue, html, css, jquery" /></picture> |
| 🔧 **Backend** | <picture>  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nodejs,express,discordjs&theme=dark" />  <img src="https://skillicons.dev/icons?i=nodejs,express,discordjs&theme=light" alt="nodejs, express, discordjs" /></picture> |
| 🗄️ **Databases & cache** | <picture>  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis&theme=dark" />  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis&theme=light" alt="postgres, mysql, mongodb, redis" /></picture> |
| ⚙️ **DevOps & OS** | <picture>  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=docker,githubactions,cloudflare,ubuntu,linux,bash,git,github&theme=dark" />  <img src="https://skillicons.dev/icons?i=docker,githubactions,cloudflare,ubuntu,linux,bash,git,github&theme=light" alt="docker, githubactions, cloudflare, ubuntu, linux, bash, git, github" /></picture> |

**Also:** <img src="https://img.shields.io/badge/Drizzle-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black" alt="Drizzle" /> <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" /> <img src="https://img.shields.io/badge/Knex.js-E34F26?style=for-the-badge" alt="Knex.js" /> <img src="https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white" alt="Mongoose" /> <img src="https://img.shields.io/badge/BullMQ-B91C1C?style=for-the-badge" alt="BullMQ" /> <img src="https://img.shields.io/badge/WebSocket-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="WebSocket" /> <img src="https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white" alt="PM2" />

<details>
<summary><b>📋 What I do with them</b></summary>

<br/>

| Area | Detail |
|------|--------|
| Foundations | Algorithms & data structures, time & space complexity, clean and readable problem solving |
| Frontend | Next.js App Router, SSR, API Routes |
| Backend | REST API design, authentication & authorization (RBAC, sessions, OAuth) |
| Realtime | Event-driven systems, WebSocket, job queues with safe retries |
| Databases | PostgreSQL first, with MySQL, MongoDB and Redis; pgAdmin for management |

</details>

---

## 📦 Selected Projects

<table>
<tr>
<td width="50%" valign="top">

### 🖥️ Admin Dashboard
**SSR dashboard for metrics, roles & operations**

<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />

- Next.js App Router + TypeScript
- Role-based access patterns
- Maintainable UI architecture for real admin workflows

**[View repo →](https://github.com/Oxgendev/nextjs-dashboard)**

</td>
<td width="50%" valign="top">

### 🗄️ Database Migrations
**Practical migration patterns for evolving schemas**

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" /> <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL" />

- Safe schema evolution examples
- Patterns usable with Knex / Prisma-style workflows
- Focus on real release safety, not toy scripts

**[View repo →](https://github.com/Oxgendev/db-migrations-examples)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎮 FiveM API
**TypeScript API layer for FiveM-related services**

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />

- REST / service boundaries for game-server tooling
- Typed contracts between dashboard, bots, and runtime

**[View repo →](https://github.com/Oxgendev/fivem-api)**

</td>
<td width="50%" valign="top">

### ⚡ FiveM Lua
**Performance-sensitive Lua scripts for real-time game servers**

<img src="https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white" alt="Lua" /> <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL" />

- Client–server validation
- State sync under load
- Tick / latency aware scripting

**[View repo →](https://github.com/Oxgendev/fivem-lua)**

</td>
</tr>
</table>

---

## 📈 Measurable Impact

| Area | Result |
|------|--------|
| ⚡ Server tick optimization | **6.8ms → 3.1ms** |
| 🚀 API latency (p95) | **120ms → 70ms** |
| 🗄️ Database load | **~30–35% reduction** |
| 🔄 Releases | **Zero data loss** across shipped updates |

---

## 📊 GitHub Snapshot

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-eight-theta.vercel.app/api?username=Oxgendev&show_icons=true&hide_border=true&cache_seconds=86400&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&icon_color=58a6ff" />
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api?username=Oxgendev&show_icons=true&hide_border=true&cache_seconds=86400" alt="GitHub Stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=Oxgendev&layout=compact&langs_count=8&hide_border=true&cache_seconds=86400&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&icon_color=58a6ff" />
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=Oxgendev&layout=compact&langs_count=8&hide_border=true&cache_seconds=86400" alt="Top Languages" />
</picture>

<details>
<summary><b>Streak & contribution graph</b></summary>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Oxgendev&hide_border=true&theme=github-dark-blue" />
  <img src="https://streak-stats.demolab.com/?user=Oxgendev&hide_border=true&theme=default" alt="GitHub Streak" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=Oxgendev&hide_border=true&area=true&theme=github-compact" />
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Oxgendev&hide_border=true&area=true&theme=github-light" alt="Contribution Graph" />
</picture>

</details>

</div>

---

## 🧱 Domain Experience

- **SaaS-style commerce panels** — auth, roles, payments, customer self-serve
- **Ops tooling** — process managers, live metrics, safe restarts
- **Realtime / game-adjacent systems** — validation, sync, latency budgets

---

## 🧭 How I Work

| Practice | Why |
|----------|-----|
| `feature/*` · `fix/*` branches | Clear intent, easy review |
| Conventional commits | Readable history & changelogs |
| CI quality gates | Catch issues before merge |
| Semantic versioning | Predictable releases |
| Prefer boring, reliable solutions | Clever code ages badly |

---

## 🔭 What I'm Exploring

- Deeper **PostgreSQL** performance (indexes, EXPLAIN, connection pooling)
- **Queue / worker** patterns at scale (BullMQ, idempotency, retries)
- Cleaner **multi-tenant** bot/platform isolation
- Stronger **observability** (structured logs, health checks, heartbeats)

---

## 🎯 Currently Open To

- Backend Engineer / Full-Stack roles
- Teams shipping real products to real users
- Relocation to **Sweden** or elsewhere in the **EU**
- Environments that value ownership, code quality, and measurable impact

<p>
  <a href="mailto:brenfrank827@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>
  <a href="https://www.linkedin.com/in/o%C4%9Fuzhan-salih-622744374/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
</p>

---

## 📫 Contact

| Where | Link |
|---|---|
| 🌐 Product | [oxchi.com](https://oxchi.com) |
| 🐙 GitHub | [github.com/Oxgendev](https://github.com/Oxgendev) |
| 💼 LinkedIn | [Oğuzhan Salih](https://www.linkedin.com/in/o%C4%9Fuzhan-salih-622744374/) |
| 📧 Email | [brenfrank827@gmail.com](mailto:brenfrank827@gmail.com) |
| 💬 Discord | `oxgendev` |

---

<div align="center">

<sub>Thanks for stopping by — always happy to talk about backend systems, databases, Discord platforms, or building products that scale.</sub>

</div>
