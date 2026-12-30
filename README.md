# gitdawnlab

Building **local-first, zero-dependency FinOps & developer audit tools** — pure Node.js ESM + built-in `node:sqlite`, browser-native playgrounds, and permissive **MIT** open source.

- **Zero npm dependencies** — no `node_modules` supply-chain surface, no build-step bloat.
- **100% local & privacy-first** — your bank statements, corporate card CSVs, workflow YAMLs, and CI logs never leave your machine (or your browser tab).
- **Pure MIT License** — free for personal, open-source, and commercial engineering teams alike.

---

## Featured Tools

| Project | What It Catches | Live Browser Playground (100% Client-Side) | Status & License |
| :--- | :--- | :--- | :--- |
| **[SubCreepGuard](https://github.com/gitdawnlab/subcreepguard)** (`v1.2.0`) | Stealth SaaS price creep (`$96 → $144/mo`), overlapping tools across **286 vendors**, idle seats, **12-month renewal cashflow cliffs**, auto-renewal notice traps (`.ics`), and pricing-page diffs. | **[Try Live →](https://gitdawnlab.github.io/subcreepguard/)** | [![CI](https://github.com/gitdawnlab/subcreepguard/actions/workflows/ci.yml/badge.svg)](https://github.com/gitdawnlab/subcreepguard/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-059669.svg)](https://github.com/gitdawnlab/subcreepguard/blob/main/LICENSE) |
| **[ActionsDiet](https://github.com/gitdawnlab/actionsdiet)** (`v1.1.0`) | GitHub Actions **whole-minute rounding tax**, flaky retry burn, **18-rule workflow linter (`AD001`–`AD018`)** with mergeable `.patch` diffs, **SARIF 2.1.0**, reusable GitHub Action, and 5-option runner cost simulator. | **[Try Live →](https://gitdawnlab.github.io/actionsdiet/)** | [![CI](https://github.com/gitdawnlab/actionsdiet/actions/workflows/ci.yml/badge.svg)](https://github.com/gitdawnlab/actionsdiet/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-059669.svg)](https://github.com/gitdawnlab/actionsdiet/blob/main/LICENSE) |

---

## Run Locally in One Command

### Docker (GHCR, Loopback-Only by Default)

```bash
# SubCreepGuard — SaaS Stealth Price Creep & Renewal Cashflow Workbench (http://127.0.0.1:8792)
docker run --rm -p 127.0.0.1:8792:8792 ghcr.io/gitdawnlab/subcreepguard:latest

# ActionsDiet — GitHub Actions Billing & Workflow Cost Auditor (http://127.0.0.1:8793)
docker run --rm -p 127.0.0.1:8793:8793 ghcr.io/gitdawnlab/actionsdiet:latest
```

### Drop ActionsDiet Directly into GitHub Actions (Zero `npm install`)

```yaml
- uses: actions/checkout@v4
- uses: gitdawnlab/actionsdiet@v1
  with:
    path: .github/workflows
    fail-on: critical
    sarif-file: actionsdiet.sarif
```

---

## Design Principles

| Principle | Implementation |
| :--- | :--- |
| **No Cloud Upload Required** | Both apps run entirely in the browser via static GitHub Pages ESM bundles, or locally via Node.js `24+` (`22.5+` supported) and `node:sqlite`. |
| **Zero External Packages** | `dependencies: {}` — isomorphic pure-JS SHA-256, RFC 4180 CSV & OFX/QFX parsers, RFC 5545 `.ics` generator, unified diff patcher, and SARIF 2.1.0 exporter. |
| **Audit-Ready Outputs** | Export Markdown executive reports, UTF-8 BOM CSV ledgers, `.ics` notice-deadline calendars, `git apply`-verified `.patch` bundles, SARIF 2.1.0, and full JSON backups. |

---

*Feedback, bug reports, and pull requests are welcome in [subcreepguard/issues](https://github.com/gitdawnlab/subcreepguard/issues) and [actionsdiet/issues](https://github.com/gitdawnlab/actionsdiet/issues).*
