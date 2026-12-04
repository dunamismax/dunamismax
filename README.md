# Stephen Sawyer

IT director, full-stack developer and web designer in Port Charlotte, Florida. I build web
applications in SvelteKit, poker solvers and engines in Rust, iPhone apps in Swift, and
automation in Python, and I run them on Ubuntu infrastructure I operate myself.

[Website](https://dunamismax.com) ·
[Services and pricing](https://dunamismax.com/services) ·
[Résumé (PDF)](https://dunamismax.com/resume.pdf) ·
[Portfolio](https://dunamismax.com/projects) ·
[Contact](https://dunamismax.com/contact) ·
[Codeberg](https://codeberg.org/dunamismax)

## Services

| Service | Price |
| --- | --- |
| **A website, designed and built for you.** Your feedback and revisions until it is how you want it, with a domain name included when it is available for $15 or less. | **$100**, one time |
| **Hosting on my own server**, the same one that runs my own sites, with HTTPS on your domain. | **$10** a month |
| **Other work:** web applications, automation, bots, iPhone apps, servers and IT. | By estimate |

Details are on the [services page](https://dunamismax.com/services).

## Current work

- **FeltPrep v1.0.0 is released.** [FeltPrep](https://feltprep.com) is an MIT-licensed,
  self-hostable no-limit Texas hold'em postflop GTO solver and study workbench, with a native
  multi-threaded Rust engine on the server, a Svelte 5 studio in the browser, and a Docker Compose
  self-hosting kit.
- **RiverMind Poker v1.0.0 and HollerKey v1.0.0 are released.**
  [RiverMind Poker](https://rivermindpoker.com) and [HollerKey](https://hollerkey.com) are live on
  the web, with native iPhone and iPad apps on TestFlight and end-to-end encrypted voice (SFrame
  under MLS).
- **Day by Word v1.0 is on the App Store.**
  [Day by Word](https://apps.apple.com/us/app/day-by-word/id6829425132) is free for iPhone and
  iPad, with a web version at [daybyword.com](https://daybyword.com).
- **FileFerry is in development.** [FileFerry](https://fileferry.app) is an MIT-licensed,
  zero-knowledge, end-to-end encrypted file transfer web app. Its transfer engine is live while
  work continues toward `v1.0.0`.
- **I direct IT for a digital X-ray dealer** and run eleven public websites and one preview on a
  single Ubuntu server, with five-minute monitoring, encrypted off-site backups and nightly
  restore drills.

## Projects

The source for every project below is public.

### Games and poker

| Project | Stack | Status |
| --- | --- | --- |
| **[FeltPrep](https://github.com/dunamismax/feltprep)**<br>MIT-licensed, self-hosted no-limit Texas hold'em GTO solver and study studio (`v1.0.0`). A native multi-threaded Rust solver (`feltprep-api`) with measured best-response exploitability and tournament ICM NashConv, interactive node locking, side-by-side comparisons, range, equity and blocker analytics, aggregate flop reports, and compact `.fpsol` storage. [feltprep.com](https://feltprep.com) | Rust · Axum · SvelteKit · PostgreSQL | Live |
| **[RiverMind Poker](https://github.com/dunamismax/rivermind-poker)**<br>No-limit Texas hold'em at two to nine seats on the web and iPhone (`v1.0.0` on the web, iPhone app on TestFlight). A fuzz-tested TypeScript and Rust engine, MCCFR bots trained in Rust, and end-to-end encrypted table voice (SFrame under MLS keys), so the site relays audio it cannot decrypt. Play money only. [rivermindpoker.com](https://rivermindpoker.com) | SvelteKit · Rust · SwiftUI · PostgreSQL | Live |

### Apps and websites

| Project | Stack | Status |
| --- | --- | --- |
| **[Day by Word](https://github.com/dunamismax/daybyword)**<br>Free Bible reading companion for iPhone, iPad and the web (`v1.0`): eight original reading plans, today's reading with widgets and reminders, and a record of your reading kept on your own device. [App Store](https://apps.apple.com/us/app/day-by-word/id6829425132) · [daybyword.com](https://daybyword.com) | Swift · SwiftUI · SvelteKit · PostgreSQL | Live |
| **[HollerKey](https://github.com/dunamismax/hollerkey)**<br>Anonymous, self-hosted, end-to-end encrypted walkie-talkie, voice calls and moderated group audio meetings (`v1.0.0` on the web, a Docker self-hosting kit, and an invite-only iOS TestFlight build). No sign-up, no text chat, and no server that can hear what is said. [hollerkey.com](https://hollerkey.com) | SvelteKit · Rust · SwiftUI · WebRTC · PostgreSQL | Live |
| **[FileFerry](https://github.com/dunamismax/fileferry)**<br>MIT-licensed, zero-knowledge, end-to-end encrypted file transfer: browser-side AES-256-GCM in 5 MiB streaming chunks, keys in the URL fragment that the server never sees, burn after download, and no sign-up. [fileferry.app](https://fileferry.app) | SvelteKit · TypeScript · WebCrypto · PostgreSQL | In development |
| **[dunamismax.com](https://github.com/dunamismax/dunamismax.com)**<br>My services and pricing, résumé, portfolio and blog. Prerendered pages, a read-only public database role, immutable releases, and no browser JavaScript. [dunamismax.com](https://dunamismax.com) | SvelteKit · PostgreSQL · Tailwind CSS | Live |
| **[Dunamis Status](https://github.com/dunamismax/status.dunamismax)**<br>Public, read-only status page for the websites, services, timers, backups and repositories on my server. A five-minute collector writes; the public app only reads. [status.dunamismax.com](https://status.dunamismax.com) | SvelteKit · PostgreSQL · systemd | Live |

### Open source, bots and teaching

| Project | Stack | Status |
| --- | --- | --- |
| **[C From The Ground Up](https://github.com/dunamismax/c-from-the-ground-up)**<br>A free, progressive C course: 38 runnable lessons from Hello World to sockets, threads and an ncurses text adventure, then debugging, undefined behavior and testing. My most-starred repository. [cfromthegroundup.com](https://cfromthegroundup.com) | C · POSIX · ncurses · SvelteKit | Published |
| **[go-web-server](https://github.com/dunamismax/go-web-server)**<br>A template for server-rendered web applications in Go: sign-up and sign-in, role-based access, an admin screen, PostgreSQL with migrations and tests against a real database, compiled into one static binary with no Node.js in the toolchain. | Go · templ · htmx · PostgreSQL · sqlc | Published |
| **[MTG Card Bot](https://github.com/dunamismax/mtg-card-bot)**<br>Discord bot for Magic: The Gathering card lookups, prices, legality and rulings through Scryfall, with typo-tolerant matching and slash-command autocomplete. | Python · discord.py · httpx | In service |

## Infrastructure

```text
Cloudflare DNS ── DNS-only A records, no proxy
  │
  ▼
Caddy ── HTTPS via Let's Encrypt, security headers, rate limits, static files
  │
  ├── SvelteKit apps on Node 26, one systemd unit each ──▶ PostgreSQL 18, one least-privilege role per job
  ├── Native Rust API server (feltprep-api: Axum + Rayon postflop GTO solver)
  ├── Voice relays (mediasoup) that forward encrypted audio they cannot decrypt
  ├── Python Discord bot
  └── RustDesk server and relay in Docker

systemd timers ── monitoring · dynamic DNS · installer builds · daily age + restic backups with restore drills
Ubuntu 26.04 LTS on Hyper-V · Tailscale · UFW · fail2ban · SSH over the tailnet only
```

## How I work

- **One web stack, plus Rust where compute demands it.** SvelteKit, TypeScript and PostgreSQL for the
  web; Rust for poker solvers, trainers and native crypto crates; Python or Swift when a project
  needs automation, a bot or a native Apple app.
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
- **Automation with a person in the loop.** Agents do routine work. Anything that changes what a
  customer pays waits for my approval.
- **Plans in writing.** Each project keeps its build plan and decision records next to the code, and says
  exactly what is finished and what is not.

The full list of tools is in [TECH_STACK.md](TECH_STACK.md). Code is on
[GitHub](https://github.com/dunamismax) and mirrored to [Codeberg](https://codeberg.org/dunamismax).
The blog has an [RSS feed](https://dunamismax.com/feed.xml).
