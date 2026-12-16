# Tech Stack

**Rust · SvelteKit 3 · Svelte 5 · TypeScript · Tailwind CSS 4 · PostgreSQL 18 (SQLx & Drizzle) · Node 26 · pnpm · Caddy**

One web stack, used everywhere it fits. Rust for self-hosted systems, agents, poker engines, and
trainers; Go, Python, and Swift where a project calls for them.

Reviewed against project source, the production server, and public HTTPS responses on December 15, 2026.

## The toolbox

| Area | Tools |
| --- | --- |
| **Rust & Systems** | Rust (`rust-toolchain.toml` pinned), Axum, Tokio, SQLx, rustls, Rayon, `mls-rs`, `str0m`, clap, zstd, Cargo workspaces |
| **Web** | SvelteKit 3, Svelte 5, strict TypeScript 6, Tailwind CSS 4, Vite, adapter-node / adapter-static, Better Auth where accounts are needed |
| **Data** | PostgreSQL 18, SQLx (Rust) and Drizzle ORM over node-postgres (`pg`) with reviewed forward-only SQL migrations |
| **Languages** | Rust · TypeScript · Go · Python · Swift · SQL · C · Bash |
| **Games & realtime** | Rust MCCFR bot trainers, real-time search, embedded postflop coaching solver, fuzz-tested TypeScript/Rust poker engine over WebSockets, SFrame (RFC 9605) + MLS (RFC 9420) encrypted WebRTC voice via mediasoup |
| **Apple** | Swift 6, SwiftUI, WidgetKit, Xcode for native iPhone and iPad clients sharing HTTPS APIs or rule specs with the web apps |
| **Python** | uv, Ruff, Pyright, pytest, discord.py, httpx |
| **Quality** | `cargo test --release --locked`, `cargo clippy`, `cargo deny`, svelte-check, `tsc --noEmit`, Node's test runner and Vitest, Playwright with axe-core, ESLint, Biome, ShellCheck, isolated PostgreSQL fixtures in tests |
| **Hosting** | Ubuntu 26.04 LTS on Hyper-V, a custom Caddy build with rate limiting, Node 26, systemd services and timers, Docker for RustDesk only |
| **Security** | Tailscale, UFW, fail2ban, SSH over the tailnet only with passwords off, Lynis audits, strict CSP headers, sandboxed systemd units, least-privilege database roles |
| **Recovery** | Daily `pg_dump` of every database, `age`-encrypted config/secrets and restic off-site snapshots of data/releases/media/models, nightly isolated restore drills for every database and application release |
| **Workflow** | Git on `main`, GitHub with Codeberg mirrors, GitHub Actions, pnpm with committed lockfiles, one exact Node, pnpm, and dependency baseline across web repos, `BUILD.md` plans and decision records in each repo |
| **Workstation** | MacBook with Apple silicon, Ghostty, VS Code, Xcode, Homebrew, mise for runtime versions |

## Public projects & delivery

| Project | Application & data | Delivery |
| --- | --- | --- |
| [OwnRMM](https://ownrmm.com) | Rust workspace (Axum, Tokio, SQLx, rustls), PostgreSQL 18 (tenant-isolated schema, job queue, hash-chained audit log), static SvelteKit 3 console and site | In development (Phase 1): project site live at `ownrmm.com` (zero-JS static files served straight by Caddy); server and agent not yet deployed |
| [RiverMind Poker](https://rivermindpoker.com) | SvelteKit, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle; TypeScript engine kept byte-identical to Rust core, Rust MCCFR bots with real-time search and embedded postflop coaching solver, mediasoup E2EE table voice; native SwiftUI iPhone app | Live: Node web + standalone mediasoup voice units behind Caddy, plus iPhone app on TestFlight; open tables survive restarts |
| [Rust From The Ground Up](https://rustfromthegroundup.com) | 64 runnable Cargo lessons in eight parts, 30 compiler-error cards, 256 quizzes, 192 exercises; SvelteKit 3 course site built directly from repository files | Live: Node 26 unit behind Caddy (`rustfromthegroundup.com`) |
| [Day by Word](https://daybyword.com) | Swift 6 / SwiftUI app for iPhone and iPad (WidgetKit, SQLite, shared reading engine); SvelteKit, PostgreSQL 18, and Drizzle for the web version | `v1.0` live on the US [App Store](https://apps.apple.com/us/app/day-by-word/id6829425132) (free, iPhone & iPad) and as an installable offline web app at [daybyword.com](https://daybyword.com) |
| [vincentsawyer.org](https://vincentsawyer.org) | SvelteKit 3, Svelte 5, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle; Python (uv) on-device pipeline for transcription and voice checks; Swift 6 / SwiftUI iPhone and iPad app on the site's `/api/v1` JSON API | Live: Node 26 unit behind Caddy, audio served with Range support, sermon and radio podcast feeds; app live on the US [App Store](https://apps.apple.com/us/app/vincent-sawyer/id6842443242) (free). Private source |
| [Apologetics](https://apologetics.page) | SvelteKit 3, Svelte 5, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle; essays and answers compiled from Markdown and published as one immutable edition per release | Live: Node 26 unit behind Caddy with a read-only database role; answer search works without JavaScript, no cookies or third-party assets |
| [C From The Ground Up](https://cfromthegroundup.com) | 38 C lessons compiling under C23 and C17; SvelteKit course site with PostgreSQL 18, Drizzle, and Better Auth for optional accounts | Live: Node 26 unit behind Caddy, lesson pages prerendered from source; mdBook mirror on GitHub Pages |
| [dunamismax.com](https://dunamismax.com) | SvelteKit 3, Svelte 5, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle | Live: Node 26 via adapter-node behind Caddy. Prerendered pages, server-rendered blog and RSS, zero browser JavaScript |
| [MTG Card Bot](https://github.com/dunamismax/mtg-card-bot) | Python 3.13, discord.py, httpx, Pillow, Scryfall API | In service: `uv` with a lockfile, immutable releases, sandboxed systemd service under its own account |
| [go-web-server](https://github.com/dunamismax/go-web-server) | Go, `net/http`, templ, htmx, Tailwind CSS 4, PostgreSQL through pgx and sqlc, goose migrations | Published template: one static binary, with a Dockerfile and Compose file |

## How it fits together

```text
Cloudflare DNS ── DNS-only A records (5-minute TypeScript DDNS updater)
      │
Caddy ── its own Let's Encrypt certificates, security headers, rate limits, static sites, reverse proxy
      │
      ├── Static files ── zero-JS sites served straight from immutable release directories
      ├── Node 26 ── SvelteKit apps, each its own systemd unit and service account, loopback only
      ├── Node 26 ── mediasoup voice relay for RiverMind Poker, forwarding encrypted audio
      ├── Python ── Discord bot under systemd
      ├── Docker ── RustDesk server and relay
      └── PostgreSQL 18 ── loopback only; separate roles for web, publishing, and migrations
```

There is no Cloudflare proxy, DNS challenge, Caddy DNS plugin, or API token for Caddy. Caddy is a
custom build with one plugin, for rate limiting, rebuilt from pinned versions and checked daily
against upstream releases. No website runs in a container. PHP-FPM and MySQL are retired from
active hosting; protected legacy material remains for recovery.

## Practices

**Application**

- Content sites are server-rendered semantic HTML. The portfolio and OwnRMM project site ship no
  browser JavaScript at all.
- Parameterized queries through SQLx or Drizzle, small connection pools, and migrations reviewed
  as SQL before they ever touch a real database, applied by a dedicated operator-only identity.
- Publishing sites read through views or roles that exclude drafts and future posts. Writers and
  readers never share credentials.
- Fonts are system fonts or self-hosted. No external CDNs, no analytics, and no third-party
  trackers.

**Deployment**

- One written platform contract covers every web project: pnpm, one Node version, exact dependency
  pins shared across repositories, the host's PostgreSQL cluster, and a conformance script that
  each repository must pass.
- Releases are built and tested outside the shared deploy lock first: type checks, lint, unit
  tests, a production build, and, where the site has one, a rehearsal against a disposable
  PostgreSQL cluster that covers outage and recovery.
- Releases are immutable and switched with an atomic `current` symlink under the deploy lock.
  Before the switch each release runs as a candidate on a spare port, from its final directory, as
  the service account, under the new unit file and against the real database, and public HTTPS is
  verified before a cutover counts as done.
- There is no rollback. Migrations are additive so the release that is still serving keeps
  working, and a release that misbehaves is fixed in a new commit and deployed forward.
- Shared services are never restarted for one site's release; Caddy only reloads after the full
  configuration validates.

**Operations**

- systemd runs applications, DDNS, installer builds, disk cleanup, and backups. Services run under
  dedicated identities with filesystem protections.
- RustDesk installers are checked against upstream SHA-256 digests, Authenticode signatures, and
  pinned certificates before they are published.
- Backups capture every database, the exact deployed releases, configuration, and service data;
  large media goes to a separate encrypted off-site repository. Restores are drilled in an isolated
  cluster, with the recovered sites booted against it; a passing timer alone is never treated as
  proof of recovery.
- Bash drives deployment and recovery tooling. PowerShell handles the Windows Hyper-V host's
  forwarding and firewall.

[Back to profile](README.md)
