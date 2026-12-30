<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Oguzhan Salih, full-stack developer and founder of Oxchi" width="100%">
</picture>

<p align="center">
  <a href="https://oxchi.com"><b>oxchi.com</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/o%C4%9Fuzhan-salih-622744374/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:brenfrank827@gmail.com"><b>Email</b></a> &nbsp;·&nbsp;
  Discord <code>oxgendev</code>
</p>

I'm the founder and lead developer of **[Oxchi](https://oxchi.com)**, a live product where communities rent their own Discord bot and run it from a web panel. I work across the whole thing: database, web app, bots and servers.

**Looking for a backend or full-stack role in Sweden or elsewhere in the EU. Open to relocation.**

## Oxchi

<a href="https://oxchi.com"><img src="./assets/oxchi.png" alt="Oxchi home page: Your own bot, live within an hour" width="100%"></a>

A customer signs in with Discord, pays, enters a bot token, and gets a running bot. No terminal, no hosting to set up.

| 50+ | 24+ | 13 |
|:---:|:---:|:---:|
| active bots | servers served | products on sale |

<sub>Active bots and servers as shown live on oxchi.com, December 2026.</sub>

### How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
  <img src="./assets/architecture-light.svg" alt="Architecture: Next.js app with PostgreSQL and Redis on the web side, calling a bot manager on Windows that runs the customer bots" width="100%">
</picture>

Pressing Start puts a job in a queue. A worker calls the bot manager, which runs the process, and the panel updates over WebSocket. Each bot can have only one start, stop or restart job at a time, so a double click can't launch it twice.

### Problems I had to solve

<details open>
<summary><b>Updating many customers' bots without losing their settings</b></summary>
<br>

Every customer runs a separate copy of a bot. Updates ship as one template package per product, and each customer's token and settings stay outside it. I roll out to a single test bot first, then to the rest.
</details>

<details>
<summary><b>Undoing a server raid while it is happening</b></summary>
<br>

The guard bot reads Discord's audit log to see who deleted a channel or changed a role, checks them against a safe list, reverts the change and strips that person's roles. Deleted channels are rebuilt from a saved copy. If the audit log never names anyone, it reports the event and punishes nobody.
</details>

<details>
<summary><b>Catching scams that contain no text</b></summary>
<br>

Hijacked accounts post scam screenshots, so keyword filters see an empty message. The bot turns each image into a small brightness fingerprint and compares its edges with known scams. It still matches after the image is resized or recompressed.
</details>

<details>
<summary><b>Answering Discord within three seconds</b></summary>
<br>

Discord drops an interaction that isn't acknowledged in time. A slow database save was enough to miss that window, so the bot now acknowledges first and updates the message when the work is done.
</details>

## What I use

| Area | Tools |
|---|---|
| **Web** | TypeScript, Next.js, React, Tailwind CSS |
| **Backend** | Node.js, Express, WebSocket, BullMQ, Zod |
| **Data** | PostgreSQL with Drizzle, MongoDB, Redis |
| **Discord and games** | discord.js, Lua for FiveM, Luau for Roblox |
| **Running it** | Docker, Coolify, PM2, GitHub Actions, Cloudflare |
| **Seeing it** | Sentry, OpenTelemetry, Prometheus metrics |

## Code

The Oxchi repository is private because it runs a paid product. I'm happy to walk through the code and the decisions behind it on a call.

## Contact

Email is best: **[brenfrank827@gmail.com](mailto:brenfrank827@gmail.com)**. You can also find me on [LinkedIn](https://www.linkedin.com/in/o%C4%9Fuzhan-salih-622744374/).
