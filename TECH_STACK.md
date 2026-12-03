<div align="center">

# Tech Stack

**SvelteKit 3 · Svelte 5 · TypeScript · Tailwind CSS 4 · Rust · PostgreSQL 18 + Drizzle/SQLx · Node 26 · pnpm · Caddy**

One web stack, used everywhere it fits. Rust for compute-heavy solvers, trainers and native crypto; Go, Python and Swift where a project genuinely needs them.

<sub>Reviewed against project source, the production server and public HTTPS responses on <b>December 3, 2026</b>.</sub>

</div>

---

## The toolbox

| Area | Tools |
| --- | --- |
| **Web** | SvelteKit 3, Svelte 5, strict TypeScript 6, Tailwind CSS 4, Vite, adapter-node / adapter-static, Better Auth where accounts are needed |
| **Rust & Systems** | Rust (`rust-toolchain.toml` pinned), Axum, Tokio, Rayon, SQLx, `mls-rs`, `str0m`, zstd, Cargo workspaces |
| **Data** | PostgreSQL 18, Drizzle ORM over node-postgres (`pg`) and SQLx (Rust) with reviewed forward-only SQL migrations |
| **Languages** | Rust · TypeScript · Go · Python · Swift · SQL · C · Bash |
| **Games, solvers & realtime** | Multi-threaded Rust DCFR/CFR+/PCFR+ GTO solver, Rust MCCFR trainers, fuzz-tested TypeScript/Rust poker engine over WebSockets, SFrame (RFC 9605) + MLS (RFC 9420) encrypted WebRTC voice via mediasoup, WebCrypto AES-256-GCM streaming |
| **Apple** | Swift 6, SwiftUI, Xcode (plus embedded Rust crates where needed) for iPhone and iPad clients sharing HTTPS APIs with the web apps |
| **Python** | uv, Ruff, Pyright, pytest, discord.py, httpx |
| **Quality** | `cargo test --release --locked`, svelte-check, `tsc --noEmit`, Node's test runner and Vitest, Playwright with axe-core, ESLint, Biome, golangci-lint, ShellCheck, isolated PostgreSQL fixtures in tests |
| **Hosting** | Ubuntu 26.04 LTS on Hyper-V, a custom Caddy build with rate limiting, Node 26, native Rust systemd services, systemd timers, Docker for RustDesk only |
| **Security** | Tailscale, UFW, fail2ban, SSH over the tailnet only with passwords off, Lynis audits, strict CSP headers, sandboxed `DynamicUser=yes` and dedicated-account systemd units, least-privilege database roles |
| **Recovery** | Daily `pg_dump` of every database, `age`-encrypted config/secrets and restic off-site snapshots of data/releases/media/models, nightly isolated restore drills for every database and application release |
| **Workflow** | Git on `main`, GitHub with Codeberg mirrors, GitHub Actions, pnpm with committed lockfiles, one exact Node, pnpm and dependency version across every repository, `BUILD.md` plans and decision records in each repo |
| **Workstation** | MacBook with Apple silicon, Ghostty, VS Code, Xcode, Homebrew, mise for runtime versions |

## Where it runs

| Project | Application & data | Delivery |
| --- | --- | --- |
| [FeltPrep](https://feltprep.com) | Pure Rust postflop GTO solver (DCFR/CFR+/PCFR+, ICM, parallel best-response) + Axum/Tokio/Rayon/SQLx API (`feltprep-api`); SvelteKit 3 + Svelte 5 studio (`adapter-static`); PostgreSQL 18 + `.fpsol` archives | `v1.0.0` live: native Rust systemd unit behind Caddy (serving static studio); MIT-licensed Docker Compose self-hosting kit |
| [RiverMind Poker](https://rivermindpoker.com) | SvelteKit, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle; TypeScript engine kept byte-identical to Rust core, offline Rust MCCFR champions, mediasoup E2EE table voice; native SwiftUI iPhone app | `v1.0.0` live: Node web + standalone mediasoup voice units behind Caddy, plus iPhone app on TestFlight; open tables survive restarts |
| [HollerKey](https://hollerkey.com) | SvelteKit, TypeScript, PostgreSQL 18; SFrame (RFC 9605) under MLS (RFC 9420) over standalone mediasoup SFU; native SwiftUI + Rust (`mls-rs`, `str0m`) iPhone & iPad app | `v1.0.0` live on web (Node + voice units behind Caddy), prebuilt multi-arch Docker Compose kit, and invite-only iOS TestFlight |
| [FileFerry](https://fileferry.app) | SvelteKit 3, Svelte 5, TypeScript, PostgreSQL 18, Drizzle; WebCrypto AES-256-GCM 5 MiB STREAM chunks, HKDF-SHA-256, atomic burn-after-download, pluggable disk/S3 blob store | In active development toward `v1.0.0`: Node systemd unit behind zero-access-log Caddy; ciphertext blobs excluded from backups |
| [dunamismax.com](https://dunamismax.com) | SvelteKit, Svelte 5, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle | Node via adapter-node behind Caddy. Prerendered pages, server-rendered blog and RSS, zero browser JavaScript |
| [Grace & Footnotes](https://graceandfootnotes.com) | SvelteKit, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle | Node behind Caddy, shell-only publishing on its own database role, scheduled posts, RSS; one small theme script |
| [vincentsawyer.org](https://vincentsawyer.org) | SvelteKit, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle; shared `/api/v1/*` mobile API backing native iOS (Swift 6 / SwiftUI) and Android (Kotlin / Jetpack Compose) apps | Node behind Caddy; validated checksummed catalog (1,980+ sermons, 42 courses); sermon media backed up off-site via restic; free iOS app live on the [App Store](https://apps.apple.com/us/app/vincent-sawyer/id6842443242) (Android ready for Google Play) |
| [Dunamis Status](https://status.dunamismax.com) | SvelteKit, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle | Read-only public app; a separate TypeScript collector on a five-minute systemd timer |
| [C From The Ground Up](https://cfromthegroundup.com) | 38 C lessons that compile as C17 and C23; SvelteKit course site with PostgreSQL 18, Drizzle and Better Auth for optional accounts | Node behind Caddy, lesson pages prerendered from the lesson sources; an mdBook mirror on GitHub Pages |
| Imaging Services website | SvelteKit, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle | Hosted review demo on Node behind Caddy, kept out of search engines; not yet launched |
| [xrayservice.net](https://xrayservice.net) + RustDesk | Prerendered SvelteKit support page with no database; RustDesk server and relay in Docker | Node behind Caddy; weekly verified Windows installer builds, TypeScript Cloudflare DDNS managing 26 A records across 11 zones on a five-minute timer |
| Field Cadence | SvelteKit, TypeScript, Tailwind CSS 4, PostgreSQL 18, Drizzle, Better Auth; a SwiftUI iPhone app on the same API | Development preview at fieldcadence.app on Node behind Caddy, kept out of search engines; not open to customers |
| [Day by Word](https://daybyword.com) | Swift 6 / SwiftUI app for iPhone and iPad (WidgetKit, SQLite, shared reading engine); SvelteKit, PostgreSQL 18 and Drizzle for the web version | `v1.0` live on the US [App Store](https://apps.apple.com/us/app/day-by-word/id6829425132) (free, iPhone & iPad) and as an installable offline web app at [daybyword.com](https://daybyword.com) |
| [MTG Card Bot](https://github.com/dunamismax/mtg-card-bot) | Python 3.13, discord.py, httpx, Pillow, Scryfall API | `uv` with a lockfile, immutable releases, a sandboxed systemd service under its own account |
| [Redemption Paid in Full](https://redemptionpaidinfull.org) | Plain HTML, one stylesheet and one small script; Python and shell checks for links, photos and Scripture quotations | The group's own shared hosting (Apache), edited by its leader in the host's file manager; not on my server |
| [go-web-server](https://github.com/dunamismax/go-web-server) | Go, `net/http`, templ, htmx, Tailwind CSS 4, PostgreSQL through pgx and sqlc, goose migrations | A template repository: one static binary, with a Dockerfile and Compose file for those who want them |
| Office automation | Python with uv, Ruff, Pyright and pytest; QuickBooks Online and Microsoft 365 through MCP connectors | Runs on my Mac, not the server; agents act on runbooks and wait for approval on anything that changes what a customer pays |
| Backup & recovery | Bash and Python tooling, `age`, restic, PostgreSQL | systemd timers; every daily run downloads the off-site snapshot and runs an isolated restore drill before publishing |

## How it fits together

```text
Cloudflare DNS ── 26 DNS-only A records across 11 zones (5-minute TypeScript DDNS updater)
      │
Caddy ── its own Let's Encrypt certificates, security headers, rate limits, static files, reverse proxy
      │
      ├── Node 26 ── SvelteKit apps, each its own systemd unit and service account, loopback only
      ├── Rust ── feltprep-api (Axum + Rayon GTO solver), sandboxed DynamicUser unit, loopback only
      ├── Node 26 ── mediasoup voice relays for RiverMind Poker and HollerKey, forwarding encrypted audio
      ├── Python ── Discord bot under systemd
      ├── Docker ── RustDesk server and relay
      └── PostgreSQL 18 ── loopback only; separate roles for web, publishing, collectors, migrations
```

There is no Cloudflare proxy, DNS challenge, Caddy DNS plugin or API token for Caddy. Caddy is a custom
build with one plugin, for rate limiting, rebuilt from pinned versions and checked daily against
upstream releases. No website runs in a container. PHP-FPM and MySQL are retired from active hosting;
protected legacy material remains for recovery.

## Practices

**Application**

- Content sites are server-rendered semantic HTML. The portfolio, Dunamis Status and the support page
  ship no browser JavaScript at all. Grace & Footnotes ships one small theme script, and every page
  reads fine without it.
- Parameterized queries through Drizzle, small connection pools, and migrations reviewed as SQL before
  they ever touch a real database, applied by a dedicated operator-only identity.
- Publishing sites read through views or roles that exclude drafts and future posts. Writers and readers
  never share credentials.
- Fonts are system fonts or self-hosted. No external CDNs and no third-party trackers. The one
  analytics tool is a self-hosted, cookieless Umami for the C course site, installed and not yet
  switched on.

**Deployment**

- One written platform contract covers every web project: pnpm, one Node version, exact dependency
  pins shared across repositories, the host's PostgreSQL cluster, and a conformance script that each
  repository must pass.
- Releases are built and tested outside the shared deploy lock first: type checks, lint, unit tests, a
  production build and, where the site has one, a rehearsal against a disposable PostgreSQL cluster
  that covers outage and recovery.
- Releases are immutable and switched with an atomic `current` symlink under the deploy lock. Before
  the switch each release runs as a candidate on a spare port, from its final directory, as the
  service account, under the new unit file and against the real database, and public HTTPS is verified
  before a cutover counts as done.
- There is no rollback. Migrations are additive so the release that is still serving keeps working,
  and a release that misbehaves is fixed in a new commit and deployed forward.
- Shared services are never restarted for one site's release; Caddy only reloads after the full
  configuration validates.

**Operations**

- systemd runs applications, monitoring, DDNS, installer builds, disk cleanup and backups. Services run
  under dedicated identities with filesystem protections.
- RustDesk installers are checked against upstream SHA-256 digests, Authenticode signatures and pinned
  certificates before they are published.
- Backups capture every database, the exact deployed releases, configuration and service data; large
  media goes to a separate encrypted off-site repository. Restores are drilled in an isolated cluster,
  with the recovered sites booted against it; a passing timer alone is never treated as proof of
  recovery.
- Bash drives deployment and recovery tooling. PowerShell handles the Windows Hyper-V host's forwarding
  and firewall.

<div align="center">

**[← Back to profile](README.md)**

</div>
