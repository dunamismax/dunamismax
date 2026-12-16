# Stephen Sawyer

IT director, full-stack software engineer, and web designer in Port Charlotte, Florida. I build
self-hosted systems and engines in Rust, server-rendered web applications in SvelteKit and strict
TypeScript, native Apple apps in Swift, and automation in Python — then run them on Ubuntu
infrastructure I operate myself.

[dunamismax.com](https://dunamismax.com) ·
[Services & pricing](https://dunamismax.com/services) ·
[Work](https://dunamismax.com/projects) ·
[Résumé (PDF)](https://dunamismax.com/resume.pdf) ·
[Contact](https://dunamismax.com/contact) ·
[Codeberg](https://codeberg.org/dunamismax)

---

## Featured project: [OwnRMM](https://github.com/dunamismax/ownrmm)

> **Self-hosted remote monitoring and management written from scratch in Rust.**
> One server (`ownrmm-server`), one small agent (`ownrmm-agent`), one PostgreSQL 18 database,
> and a static SvelteKit console behind Caddy. MIT licensed, one edition, no paid tier, and no
> telemetry.

OwnRMM is my primary active project, built in the open to replace commercial RMM suites on a real
Windows fleet first (Windows 10, 11, and Server in 1.0, macOS and Linux after). Phase 0 is complete
and Phase 1 is in progress: the wire protocol, offline release-manifest checks, tenant-isolated
PostgreSQL schema, hash-chained audit log, and operator sign-in with password, TOTP, sessions,
roles, and step-up are built; passkeys, agent enrollment, and the Windows agent come next.

[ownrmm.com](https://ownrmm.com) · [Repository](https://github.com/dunamismax/ownrmm) · [Build tracker](https://github.com/dunamismax/ownrmm/blob/main/BUILD.md)

## What I'm shipping and running

- **[OwnRMM](https://ownrmm.com) (In development, Phase 1):** project site live at `ownrmm.com`; building the Rust server, agent, policy engine, and static operator console in the open.
- **[Rust From The Ground Up](https://rustfromthegroundup.com) (Live):** a free, progressive 64-lesson Rust course in eight parts with 30 compiler-verified error cards, 256 compiler-verified quizzes, and 192 self-checking Cargo exercises — sister course to [C From The Ground Up](https://cfromthegroundup.com).
- **[RiverMind Poker](https://rivermindpoker.com) (Live):** free no-limit Texas hold'em (cash tables, tournaments, private home games, Strategy Trainer) with evaluated Rust-trained MCCFR bots, real-time search, end-to-end encrypted table voice (SFrame under MLS), and a native SwiftUI iPhone app on TestFlight.
- **[Day by Word](https://daybyword.com) (Live, v1.0):** free Bible reading companion on the [Apple App Store](https://apps.apple.com/us/app/day-by-word/id6829425132) (iPhone & iPad) and as an installable offline web app.
- **[vincentsawyer.org](https://vincentsawyer.org) (Live):** the website and free [iPhone & iPad app](https://apps.apple.com/us/app/vincent-sawyer/id6842443242) I built for my father, Pastor Vincent Sawyer: more than 1,600 sermon recordings with podcast feeds, the 340 broadcasts of his radio program "Faithful Word", about 1,370 sermon notes, and 41 free courses, browsable by Scripture and searchable down to the words spoken in the sermons.
- **[Apologetics](https://apologetics.page) (Live):** Christian essays and short answers to questions about Jesus, the Trinity, and the Bible, starting with "If Jesus Is God, Why Does He Have a God?" and 13 linked Quick Answers, every claim tied to a source a reader can check.
- **IT operations & self-hosting:** I direct IT for a nationwide digital X-ray dealer and operate nine public websites and one development preview on a self-administered Ubuntu server with Caddy, PostgreSQL 18, and nightly encrypted backups with isolated restore drills.

## Public projects

Every project listed here has public source on GitHub, except vincentsawyer.org, my father's
ministry site, whose repository is private: its links go to the live site and the App Store.

### Systems & infrastructure

| Project | Stack | Status |
| --- | --- | --- |
| **[OwnRMM](https://github.com/dunamismax/ownrmm)**<br>Self-hosted RMM written from scratch in Rust: one server, one small agent, PostgreSQL 18, and a static SvelteKit console. Multi-tenant from the first migration, Microsoft Defender and Windows Update as enforced policy, offline-signed agent updates, RustDesk integration, and a hash-chained audit log. MIT licensed, no paid tier, no telemetry. [ownrmm.com](https://ownrmm.com) | Rust · Axum · PostgreSQL · SvelteKit · Caddy | In development |

### Games & poker

| Project | Stack | Status |
| --- | --- | --- |
| **[RiverMind Poker](https://github.com/dunamismax/rivermind-poker)**<br>Free no-limit Texas hold'em at two to nine seats on the web and iPhone (TestFlight): cash tables, Sit & Go and multi-table tournaments, private home games, and a built-in Strategy Trainer. A fuzz-tested TypeScript engine kept byte-identical to its Rust core, evaluated Rust MCCFR bots with real-time search and an embedded postflop coaching solver, and end-to-end encrypted table voice (SFrame/MLS over mediasoup). Play money only. GPL-3.0. [rivermindpoker.com](https://rivermindpoker.com) | SvelteKit · Rust · TypeScript · SwiftUI · PostgreSQL | Live |

### Apps & websites

| Project | Stack | Status |
| --- | --- | --- |
| **[Day by Word](https://github.com/dunamismax/daybyword)**<br>Free Bible reading companion for iPhone, iPad, and the web (`v1.0`): eight original plans, widgets, reminders, Siri/Shortcuts, printable weeks, calendar export, and an offline PWA powered by one shared Swift/TypeScript reading-rule specification. Keeps every reader's record on their own device. [App Store](https://apps.apple.com/us/app/day-by-word/id6829425132) · [daybyword.com](https://daybyword.com) | Swift · SwiftUI · SvelteKit · PostgreSQL | Live |
| **[vincentsawyer.org](https://vincentsawyer.org)**<br>The website and permanent archive of my father's preaching and teaching: more than 1,600 sermon recordings from 1991 to 2026 with podcast feeds, the 340 "Faithful Word" radio broadcasts, about 1,370 sermon notes and 41 courses as free PDFs, pages for every passage of Scripture, search across notes, syllabi, and sermon transcripts, and an online reader for his book. An on-device Python pipeline transcribes each recording and checks the speaker's voice before it is published. A free native SwiftUI iPhone and iPad app with no third-party dependencies, offline audio, and no tracking runs on the site's own JSON API. Private source. [vincentsawyer.org](https://vincentsawyer.org) · [App Store](https://apps.apple.com/us/app/vincent-sawyer/id6842443242) | SvelteKit · TypeScript · PostgreSQL · SwiftUI · Python | Live |
| **[dunamismax.com](https://github.com/dunamismax/dunamismax.com)**<br>My services and pricing, résumé, portfolio, and plain-text blog. Prerendered pages, server-rendered posts and RSS, a read-only public database role, immutable releases, and zero browser JavaScript. [dunamismax.com](https://dunamismax.com) | SvelteKit · TypeScript · Tailwind CSS · PostgreSQL | Live |
| **[Apologetics](https://github.com/dunamismax/apologetics)**<br>A Christian study and writing desk with a reading site: essays and short answers to questions about Jesus, the Trinity, and the Bible, with sources a reader can check and opposing readings stated fairly. Each release publishes an immutable edition to PostgreSQL behind a read-only role; answer search works with or without JavaScript, with no analytics, cookies, or third-party assets. [apologetics.page](https://apologetics.page) | SvelteKit · TypeScript · Tailwind CSS · PostgreSQL | Live |

### Courses, bots & templates

| Project | Stack | Status |
| --- | --- | --- |
| **[Rust From The Ground Up](https://github.com/dunamismax/rustfromthegroundup)**<br>A free, progressive Rust course: 64 runnable Cargo lessons across eight parts, from `println!` to ownership, traits, async networking, `unsafe` Rust, C interop, and a persistent key-value store capstone, with 30 deliberate compiler-error lessons, 256 quizzes, and 192 exercises. MIT. [rustfromthegroundup.com](https://rustfromthegroundup.com) | Rust · Cargo · Tokio · SvelteKit · TypeScript | Live |
| **[C From The Ground Up](https://github.com/dunamismax/c-from-the-ground-up)**<br>A free, progressive C course: 38 runnable lessons in six parts (C23 with C17 fallback), from Hello World to sockets, processes, threads, and an ncurses text adventure, plus debugging, undefined behavior, and testing. My most-starred public repository. [cfromthegroundup.com](https://cfromthegroundup.com) · [Book edition](https://dunamismax.github.io/c-from-the-ground-up/) | C · POSIX · ncurses · SvelteKit · mdBook | Published |
| **[MTG Card Bot](https://github.com/dunamismax/mtg-card-bot)**<br>Discord bot for Magic: The Gathering card lookups, pricing, legality, and rulings through Scryfall, with inline `[[card]]` triggers, slash-command autocomplete, typo-tolerant matching, and multi-card composite images. | Python · discord.py · httpx · uv · systemd | In service |
| **[go-web-server](https://github.com/dunamismax/go-web-server)**<br>A starting point for server-rendered web applications in Go: sign-up and sign-in, role-based access, an admin screen, PostgreSQL with migrations, and tests against a real database, compiled into one static binary with no Node.js in the toolchain. My second most-starred public repository. | Go · templ · htmx · PostgreSQL · sqlc | Published |

## Services

I build and host custom websites at a flat price, and take on custom software, automation, and
self-hosting or IT work by estimate.

| Service | Price |
| --- | --- |
| **Custom website — design & build.** Built from scratch for your business, church, or project, with feedback and tweaks until it is exactly how you want it. | **\$250**, one time |
| **Hosting & domain name.** Hosted on my own server with HTTPS, monitoring, nightly encrypted backups, and your domain name included (when available for \$15 or less). | **\$10** a month |
| **Custom software, self-hosting & IT.** Web applications, automation, bots, Apple apps, servers, backups, and remote support. | By estimate |

Full details are on [dunamismax.com/services](https://dunamismax.com/services), or email
[dunamismax@tutamail.com](mailto:dunamismax@tutamail.com).

## Infrastructure

```text
Cloudflare DNS ── DNS-only A records, no proxy
  │
  ▼
Caddy ── automatic HTTPS via Let's Encrypt, security headers, rate limits, static sites
  │
  ├── Static releases served straight from disk (ownrmm.com)
  ├── SvelteKit apps on Node 26, one systemd unit each ──▶ PostgreSQL 18, least-privilege roles
  ├── Voice relay (mediasoup) forwarding E2E encrypted audio it cannot hear
  ├── Python Discord bot (systemd)
  └── RustDesk server and relay in Docker

systemd timers ── dynamic DNS · installer builds · nightly age + restic backups with restore drills
Ubuntu 26.04 LTS on Hyper-V · Tailscale · UFW · fail2ban · SSH over the tailnet only
```

## How I work

- **One web stack, plus Rust for systems and compute.** SvelteKit, strict TypeScript, Tailwind CSS,
  and PostgreSQL for the web; Rust for self-hosted systems, agents, poker engines, and trainers;
  Python or Swift when a project calls for automation, bots, or native Apple apps.
- **Simple, fast, and inspectable.** Server-rendered semantic HTML first, zero unnecessary scripts,
  no third-party trackers, and dependencies that earn their keep.
- **Least privilege by default.** Separate service accounts and PostgreSQL roles for web reads,
  publishing, and migrations. Secrets never live in a repository or a build.
- **Fix-forward releases.** Immutable commit directories, atomic `current` symlink switches, and a
  shared deploy lock. Every release passes a real candidate check before taking traffic; bad
  releases are fixed in a new commit rather than rolled back.
- **One written platform contract.** Every web project shares the same pinned Node, pnpm, and
  PostgreSQL baseline and keeps its build plan and decision records right beside the code.
- **Human in the loop.** Automation handles routine work; anything that changes what a customer
  pays waits for explicit approval.

---

The full toolbox is in [TECH_STACK.md](TECH_STACK.md). Public code lives on
[GitHub](https://github.com/dunamismax) and mirrors to [Codeberg](https://codeberg.org/dunamismax).
The blog has an [RSS feed](https://dunamismax.com/feed.xml).
