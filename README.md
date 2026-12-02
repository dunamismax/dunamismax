<div align="center">

# Stephen Sawyer

### I build the software. I run the servers.

IT director, full-stack developer and web designer in Port Charlotte, Florida. Websites built by
hand and hosted on my own server, web apps in **SvelteKit**, poker solvers and engines in **Rust**,
iPhone apps in **Swift**, and office automation in **Python**, all on Ubuntu infrastructure I
operate myself.

[![Website](https://img.shields.io/badge/dunamismax.com-0d0f13?style=for-the-badge&logo=svelte&logoColor=f0b254)](https://dunamismax.com)
[![Services](https://img.shields.io/badge/Services_%26_pricing-f0b254?style=for-the-badge&logoColor=1a1205)](https://dunamismax.com/services)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9_(PDF)-0d0f13?style=for-the-badge&logo=readdotcv&logoColor=f0b254)](https://dunamismax.com/resume.pdf)
[![Portfolio](https://img.shields.io/badge/Portfolio-0d0f13?style=for-the-badge&logo=bookstack&logoColor=f0b254)](https://dunamismax.com/projects)
[![Contact](https://img.shields.io/badge/Contact-0d0f13?style=for-the-badge&logo=tuta&logoColor=f0b254)](https://dunamismax.com/contact)
[![Codeberg](https://img.shields.io/badge/Codeberg-0d0f13?style=for-the-badge&logo=codeberg&logoColor=f0b254)](https://codeberg.org/dunamismax)

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_18-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## Work with me

| | What | Price |
| :-: | --- | --- |
| 🌐 | **A website, designed and built for you.** Your feedback and tweaks until it is exactly how you want it, with a domain name included when it is available for $15 or less. | **$100**, one time |
| 🏠 | **Hosting on my own server**, the same one that runs my own sites, with HTTPS on your domain. | **$10** a month |
| 🧰 | **Anything else:** web applications, automation, bots, iPhone apps, servers and IT work. | By estimate |

**[Services and pricing →](https://dunamismax.com/services)** · **[Résumé (PDF) →](https://dunamismax.com/resume.pdf)** · **[Email me →](https://dunamismax.com/contact)**

## Right now

- **Building my flagship Rust poker solver.** [FeltPrep](https://feltprep.com) is an MIT-licensed,
  self-hostable no-limit Texas hold'em postflop GTO solver and study workbench with a native
  multi-threaded Rust engine on the server and a Svelte 5 studio in the browser.
- **Finishing RiverMind Poker 1.0.** [RiverMind Poker](https://rivermindpoker.com) deals no-limit
  hold'em against labelled bots for play money, with end-to-end encrypted table voice and a native
  iPhone app closing out for `v1.0.0`.
- **Shipping standalone encrypted voice.** [HollerKey](https://hollerkey.com) turns that
  SFrame-under-MLS voice stack into an anonymous, self-hosted walkie-talkie, voice call and group
  meeting platform on the web and iOS.
- **Directing IT for a digital x-ray dealer,** where AI agents now run the back office under my
  approval: customer email, quotes, renewal invoices and the contract tracker.
- **Shipping on one stack.** Every deployed web app runs on SvelteKit 3, Svelte 5, TypeScript and
  Tailwind CSS 4 on Node 26 (or static behind Caddy), with PostgreSQL 18 and Drizzle/SQLx wherever
  there is data to keep, and Rust for compute-heavy engines.
- **Keeping ten public websites and previews up** on a single Ubuntu server, with monitoring,
  encrypted backups and restore drills.

## Games & poker

| | Project | Stack | |
| :-: | --- | --- | :-: |
| 🧮 | **[FeltPrep](https://github.com/dunamismax/feltprep)**<br>MIT-licensed, self-hosted no-limit Texas hold'em GTO solver and study studio. Native multi-threaded Rust solver (`feltprep-api`) with measured best-response exploitability & tournament ICM NashConv, interactive node locking, side-by-side comparisons, range/equity/blocker analytics, and compact `.fpsol` storage. [Open studio](https://feltprep.com) | Rust · Axum · SvelteKit · PostgreSQL | `live` |
| ♠️ | **[RiverMind Poker](https://github.com/dunamismax/rivermind-poker)**<br>No-limit Texas hold'em at 2 to 9 seats on the web and iPhone. A fuzz-tested TypeScript/Rust engine, memory-mapped MCCFR champion bots served from a Rust core, and end-to-end encrypted table voice (SFrame under MLS keys) so the site relays sound it cannot hear. [Play it](https://rivermindpoker.com) | SvelteKit · Rust · SwiftUI · PostgreSQL | `live` |

## Websites & publishing

| | Project | Stack | |
| :-: | --- | --- | :-: |
| 📜 | **[vincentsawyer.org](https://vincentsawyer.org)**<br>The website and permanent archive of my father's ministry: sermons, Bible studies, and pastoral training courses, with original files preserved byte-for-byte. | SvelteKit · PostgreSQL · Drizzle | `live` |
| ✒️ | **[Grace & Footnotes](https://graceandfootnotes.com)**<br>My Christian writing site, with scheduled publishing, RSS, study dates and downloads. Every page reads fully without JavaScript. | SvelteKit · PostgreSQL · Drizzle | `live` |
| ✝️ | **[Redemption Paid in Full](https://redemptionpaidinfull.org)**<br>The outreach website for a Christian biker group in Southwest Florida. Deliberately plain HTML, one stylesheet and one small script, so the group's leader edits the wording and adds photos himself. Private source. | HTML · CSS · JavaScript | `live` |
| 🧭 | **[dunamismax.com](https://github.com/dunamismax/dunamismax.com)**<br>My services and pricing, résumé, portfolio and blog. Prerendered pages, a read-only public database role, immutable releases, and no browser JavaScript. | SvelteKit · PostgreSQL · Tailwind CSS | `live` |
| 🏥 | **[Imaging Services website](https://dunamismax.com/projects#imaging-services)**<br>A thirteen-page replacement for a company WordPress site, hosted as a review demo before launch. Private source. | SvelteKit · PostgreSQL · Drizzle | `demo` |

## Apps in development

Field Cadence and Day by Word run on their own domains as development previews, kept out of search engines until they are ready. HollerKey is live on the web and in TestFlight ahead of its 1.0 release.

| | Project | Stack | |
| :-: | --- | --- | :-: |
| 📻 | **[HollerKey](https://github.com/dunamismax/hollerkey)**<br>Anonymous, self-hosted, end-to-end encrypted walkie-talkie, voice calls and group audio meetings: zero sign-up, zero text chat, and no server that can hear what is said. Live on the web and in iOS TestFlight. [hollerkey.com](https://hollerkey.com) | SvelteKit · SwiftUI · WebRTC · PostgreSQL | `live` |
| 📖 | **[Day by Word](https://github.com/dunamismax/daybyword)**<br>A Bible reading companion for iPhone, iPad and the web: pick a plan, see today's reading, keep an honest record, and get a welcoming way back after missed days. | Swift · SwiftUI · SvelteKit · PostgreSQL | `preview` |
| 🛠️ | **[Field Cadence](https://dunamismax.com/projects#field-cadence)**<br>Field-service software for x-ray and imaging dealers: every machine by serial number, computed due dates, nightly proposed schedules, and an offline-capable technician app. Private source. | SvelteKit · Better Auth · PostgreSQL · SwiftUI | `preview` |

## Infrastructure & operations

| | Project | Stack | |
| :-: | --- | --- | :-: |
| 🖥️ | **[Company remote support](https://xrayservice.net)**<br>Self-hosted RustDesk server and relay for my whole company, with a support site that hands customers a preconfigured Windows client, built weekly and verified against upstream digests and Authenticode signatures. | RustDesk · Docker · SvelteKit · Caddy | `in service` |
| 🤖 | **[Office automation](https://dunamismax.com/projects#office-automation)**<br>The back office of the imaging company I work for, run by AI agents under my approval: customer email, quotes, renewal invoices, follow-ups on unpaid invoices and the support-contract tracker. A Python tool with 30 commands and 360 tests reconciles QuickBooks Online against the trackers. Private source. | Python · uv · QuickBooks Online · MCP | `in service` |
| 📈 | **[Dunamis Status](https://status.dunamismax.com)**<br>Operations dashboard for site health, services, backups, incidents, deployments and repository status. A five-minute collector writes; the public app only reads. [Source](https://github.com/dunamismax/status.dunamismax) | SvelteKit · PostgreSQL · systemd | `live` |
| 🔐 | **[Backup & recovery](https://dunamismax.com/projects#backups)**<br>Daily age-encrypted snapshots of every database, each site's exact release and the server's configuration, kept off the server, plus an encrypted off-site copy of the large media. Every run restores the databases into an isolated cluster and boots the recovered sites against them. | Bash · Python · PostgreSQL · age · restic | `scheduled` |
| 🌐 | **[Dynamic DNS automation](https://dunamismax.com/projects#dns-automation)**<br>A TypeScript updater on a five-minute timer keeps selected Cloudflare DNS records pointed at the server's public address, with drift checks and a dry-run mode. | TypeScript · Node · systemd | `scheduled` |

## Open source, bots & teaching

| | Project | Stack | |
| :-: | --- | --- | :-: |
| 📘 | **[C From The Ground Up](https://github.com/dunamismax/c-from-the-ground-up)**<br>A free, progressive C course: 38 runnable lessons from Hello World to sockets, threads and an ncurses text adventure, then debugging, undefined behavior and testing. My most-starred repository. [cfromthegroundup.com](https://cfromthegroundup.com) | C · POSIX · ncurses · SvelteKit | `published` |
| 🐹 | **[go-web-server](https://github.com/dunamismax/go-web-server)**<br>A template for server-rendered web applications in Go: sign-up and sign-in, role-based access, an admin screen, PostgreSQL with migrations and tests against a real database, compiled into one static binary with no Node.js in the toolchain. | Go · templ · htmx · PostgreSQL · sqlc | `published` |
| 🃏 | **[MTG Card Bot](https://github.com/dunamismax/mtg-card-bot)**<br>Discord bot for Magic: The Gathering card lookups, prices, legality and rulings through Scryfall, with typo-tolerant matching and slash-command autocomplete. | Python · discord.py · httpx | `in service` |

## One server, everything on it

```text
Cloudflare DNS ── DNS-only records, no proxy
  │
  ▼
Caddy ── HTTPS via Let's Encrypt, security headers, rate limits, static files
  │
  ├── SvelteKit apps on Node 26, one systemd unit each ──▶ PostgreSQL 18, one least-privilege role per job
  ├── Voice relays (mediasoup) that forward encrypted audio they cannot decrypt
  ├── Python Discord bot
  └── RustDesk server + relay in Docker

systemd timers ── monitoring · DDNS · installer builds · daily age-encrypted backups
Ubuntu 26.04 LTS on Hyper-V · Tailscale · UFW · fail2ban · SSH over the tailnet only
```

## How I work

- **One stack, used deliberately.** SvelteKit, TypeScript and PostgreSQL for the web. Python or Swift
  only when the project actually needs a model, a bot or a native app.
- **Pages that work without JavaScript.** Server-rendered, semantic HTML first; scripts only where a
  feature needs them.
- **Least privilege by default.** Separate service accounts and database roles for readers, publishers,
  collectors and migrations. Secrets never live in a repository or a build.
- **Releases that only move forward.** Immutable releases, atomic symlink switches and a shared deploy
  lock. Each release first runs as a candidate against the real database, under the service's own
  account and sandbox, and takes traffic only if it passes. There is no rollback: a bad release is
  fixed in a new commit.
- **One written standard.** Every web project follows the same platform contract: pnpm, one Node
  version, exact dependency pins, the host's PostgreSQL. A conformance check is the definition of done.
- **Automation with a person in the loop.** Agents do the routine office work. Anything that
  changes what a customer pays waits for my approval, and nothing takes money out of the books.
- **Plans in writing.** Each project keeps its build plan and decision records next to the code, and says
  exactly what is finished and what is not.

<div align="center">

**[Full tech stack →](TECH_STACK.md)**

<sub>Code on <a href="https://github.com/dunamismax">GitHub</a>, mirrored to <a href="https://codeberg.org/dunamismax">Codeberg</a> · <a href="https://dunamismax.com/feed.xml">RSS</a></sub>

</div>
