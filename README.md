<p align="center">
  <a href="https://github.com/Blackmarket-coa/blackmask/actions/workflows/build-browser.yml?query=branch:main" target="_blank"><img src="https://github.com/Blackmarket-coa/blackmask/actions/workflows/build-browser.yml/badge.svg?branch=main" alt="GitHub Workflow browser build on main" /></a>
  <a href="https://github.com/Blackmarket-coa/blackmask/actions/workflows/build-web.yml?query=branch:main" target="_blank"><img src="https://github.com/Blackmarket-coa/blackmask/actions/workflows/build-web.yml/badge.svg?branch=main" alt="GitHub Workflow web build on main" /></a>
</p>

---

# Black Mask

> **App direction (2026-11-20):** The [Blackmask app plan](docs/black-mask/app-plan.md) defines the approved minimalist messenger, private Spaces, and separately locked Vault experience for iOS and Android. It reuses Blackout communication infrastructure and this repository's vault foundation. This is planned app scope, not a claim that a mobile app or complete integration exists here.

> **Implementation review (2026-11-12):** [Source/CI status and launch gaps](docs/black-mask/implementation-status-2026-11-12.md) distinguishes browser/privacy code from real-browser and backend verification. Enhancement features are **one-time purchases; no subscription**. The current code does not establish a standalone social/chat replacement; communications integration requires separate verification.

Black Mask is a privacy and counter-surveillance product that gives individuals the tools to
understand, reduce, and control the data collected about them — detecting tracking and
surveillance, reducing data collection, increasing anonymity, and exposing exposure, all within
legal boundaries.

This repository is a fork of the [Bitwarden](https://bitwarden.com) clients monorepo. It reuses
Bitwarden's battle-tested auth/vault/sync spine ("login once, protected everywhere") and builds
Black Mask's privacy layer on top of it, rather than reimplementing encrypted sync and credential
storage from scratch. **No new encryption logic is added here** — see
[`.claude/CLAUDE.md`](.claude/CLAUDE.md) for that rule and other project conventions.

## Planning and research

The [app plan](docs/black-mask/app-plan.md) connects the [25-problem user map](docs/black-mask/problem-solution-map.md), [user earning plan](docs/black-mask/user-earning-plan.md), [phone/hidden-device OSS inventory](docs/black-mask/hidden-device-detection-oss-research.md), and [privacy/security OSS inventory](docs/black-mask/privacy-security-oss-research.md). Research candidates are distinct from implemented or verified features; no new dependencies are imported by these plans.

## Monetization direction

Optional enhancements, bundles, organization tools, and finite services are one-time purchases. **Hosted storage is the only recurring charge.** The [monetization plan](docs/black-mask/monetization-plan.md) records all proposed revenue strategies and the free core; these are planning candidates, not implemented products or settled prices.

## What's here

This repo houses the client applications — everything except the mobile apps:

- **`apps/browser`** — the primary v1 Black Mask surface. A starter tracker-blocking list, fingerprint-exposure measurement, a persona vault with
  per-persona browsing containers, phishing protection, a data-exposure dashboard, an on-device
  AI-generated media detector, and a privacy-score dashboard, alongside the inherited Bitwarden
  vault/autofill/sync functionality. Each feature is documented in the
  [feature reference](docs/black-mask/features.md).
- **`apps/web`** — the self-hosted web vault, the second shipping surface. CI builds it with
  `npm run dist:oss:selfhost` ([`build-web.yml`](.github/workflows/build-web.yml)).
- **`apps/desktop`**, **`apps/cli`** — inherited from the Bitwarden fork and rebranded, but they
  have no build workflows and are not shipping surfaces; they pick up shared-library changes.
- **`libs/*`** — shared code across the apps (vault, auth, sync, generators, UI, etc.).
- **`docs/black-mask/`** — the Black Mask engineering documentation: how the product spec maps onto
  this codebase, what's reused vs. net-new, and the v1 build sequence. Start with
  [`docs/black-mask/README.md`](docs/black-mask/README.md).
- **`third_party/`** — only an inventory: [`third_party/README.md`](third_party/README.md) lists the
  open-source projects referenced by the Black Mask build map, with pinned upstream commits and
  license cautions, and [`fetch-large-sources.sh`](third_party/fetch-large-sources.sh) re-clones
  two of them on demand. The vendored source trees themselves were removed in commit `2ac39234`.
  Not part of the monorepo build.

## Standalone browser/web release scope (v1)

The standalone foundation v1 ships as the **browser extension** (`apps/browser`) plus the **self-hosted web vault**
(`apps/web`) — **no local VPN**. Everything runs on the user's own devices plus a self-hosted
backend; there's no dependency on a larger coalition network. The original plan paired the
extension with an Android app; [`CONSOLIDATION.md`](CONSOLIDATION.md) re-scoped the shipping
surfaces to the two above, and this repository contains no Android code. Backend services are
sibling repositories referenced only at the client-contract level from this repo. The client's
default server, `https://vault.blackmask.app`, is not live yet — see
[launch prerequisites](docs/black-mask/README.md#launch-prerequisites). The feature-to-subsystem
mapping and risks are in
[`docs/black-mask/engineering-execution-plan.md`](docs/black-mask/engineering-execution-plan.md).

## Attribution & license

Black Mask builds on the GPLv3-licensed [Bitwarden clients](https://github.com/bitwarden/clients)
codebase. The forked client code remains under GPLv3 — see [`LICENSE_GPL.txt`](LICENSE_GPL.txt) and
[`LICENSE_BITWARDEN.txt`](LICENSE_BITWARDEN.txt). Bitwarden is a trademark of Bitwarden, Inc.; this
project is an independent fork and is not affiliated with or endorsed by Bitwarden, Inc.

## Contribute

Code contributions are welcome. Please commit pull requests against the `main` branch. See
[`CONTRIBUTING.md`](CONTRIBUTING.md) for how the underlying client codebase is organized and built,
and [`docs/black-mask/`](docs/black-mask/) for how Black Mask features map onto that codebase.

Security audits and feedback are welcome — see [`SECURITY.md`](SECURITY.md) for how to report an
issue.


## Shared privacy and security documentation

Blackmask owns everyday personal and organization privacy/security controls, private collaboration and the separately locked Vault.

- [Blackmask individual and organization security plan](https://github.com/Blackmarket-coa/blackmask/blob/main/docs/black-mask/individual-and-organization-security-plan.md) — 36 proposed workflows, audiences, permissions, recovery and integration boundaries.
- [Shared privacy and security OSS catalogue](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/product/BLACKOUT_PRIVACY_SECURITY_OSS_CATALOG.md) — evaluated app, companion, server and development-tool candidates, with primary sources, maintenance/license cautions and screening evidence.
- [Blackmask software map](https://github.com/Blackmarket-coa/blackmask/blob/main/docs/black-mask/software-map.md) — the six Privacy sections, workflow ownership and cross-app handoffs.

These are planning and evaluation references. Feature implementation, dependency adoption and production readiness require their own evidence.
