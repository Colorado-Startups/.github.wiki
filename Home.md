<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/logo/emblem-512.png" alt="Colorado Startups crest" width="96">

# Colorado Startups Org (`.github`) Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart TB
  GH[".github org hub"] --> PROF["profile/README.md (#42 merged)"]
  GH --> CT["cloud-test"]
  GH --> CP["ci-pool"]
  GH --> WT["workflow-templates"]
  GH --> Q["quality/"]
  PROF --> REG6["Six Regions Under 100 sq mi<br/>Brand v5.0.0-rc.3 · Decisions 125 to 127"]
```

[![Map of Colorado and six startup regions](https://coloradostartups.org/maps/colorado.svg?v=6-regions)](https://coloradostartups.org/regions/)

## 📊 Six Locked Regions (`< 100 sq mi`, Activity Ranked `#1` to `#6`)

| Rank | Region | Area | Core Towns | Domain / Live Page |
|---:|---|---:|---|---|
| `#1` | <img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/crests/photon-mountain-512.png" width="24" alt=""> [Photon Mountain](https://github.com/Colorado-Startups/photon-mountain) | `75 sq mi` (`0.79x`) | Boulder, Golden, Arvada, Denver | [Region page](https://coloradostartups.org/regions/photon-mountain/) (`photonmountain.co`) |
| `#2` | <img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/crests/space-peak-512.png" width="24" alt=""> [Space Peak](https://github.com/Colorado-Startups/space-peak) | `89 sq mi` (`0.94x`) | Colorado Springs, Fountain | [`spacepeak.co`](https://spacepeak.co) · [Region page](https://coloradostartups.org/regions/space-peak/) |
| `#3` | <img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/crests/fusion-canyon-512.png" width="24" alt=""> [Fusion Canyon](https://github.com/Colorado-Startups/fusion-canyon) | `81 sq mi` (`0.85x`) | Fort Collins, Loveland, Windsor | [Region page](https://coloradostartups.org/regions/fusion-canyon/) (`fusioncanyon.co`) |
| `#4` | <img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/crests/aero-plateau-512.png" width="24" alt=""> [Aero Plateau](https://github.com/Colorado-Startups/aero-plateau) | `92 sq mi` (`0.97x`) | Centennial, Lone Tree, Greenwood Village | [Region page](https://coloradostartups.org/regions/aero-plateau/) (`aeroplateau.co`) |
| `#5` | <img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/crests/therma-mesa-512.png" width="24" alt=""> [Therma Mesa](https://github.com/Colorado-Startups/therma-mesa) | `97 sq mi` (`1.02x`) | Durango, Bayfield | [Region page](https://coloradostartups.org/regions/therma-mesa/) (`thermamesa.co`) |
| `#6` | <img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/crests/genome-basin-512.png" width="24" alt=""> [Genome Basin](https://github.com/Colorado-Startups/genome-basin) | `82 sq mi` (`0.86x`) | Aurora (CU Anschutz/Fitzsimons), Glendale, Cherry Hills Village | [Region page](https://coloradostartups.org/regions/genome-basin/) (`genomebasin.co`; `biosciencebasin.co` 301) |

## 🏛️ Open Data, Hubs & Tools

| Area | Repositories | Live Surface |
|---|---|---|
| Main website & MCP | [`website`](https://github.com/Colorado-Startups/website) | [`coloradostartups.org`](https://coloradostartups.org) |
| Public hubs & catalogs | [`startup-leaderboard`](https://github.com/Colorado-Startups/startup-leaderboard) · [`investor-leaderboard`](https://github.com/Colorado-Startups/investor-leaderboard) · [`events`](https://github.com/Colorado-Startups/events) · [`resources`](https://github.com/Colorado-Startups/resources) · [`startup-credits`](https://github.com/Colorado-Startups/startup-credits) | [Leaderboard](https://coloradostartups.org/leaderboard/) · [Investors](https://coloradostartups.org/investors/) · [Events](https://coloradostartups.org/events/) · [Resources](https://coloradostartups.org/ecosystem-canvas/) · [Perks](https://coloradostartups.org/perks/) |
| Brand & visual tokens | [`brand`](https://github.com/Colorado-Startups/brand) | [Brand guide](https://colorado-startups.github.io/brand/) |
| Open-source founder tools | [`legallas`](https://github.com/Colorado-Startups/legallas) · [`linken`](https://github.com/Colorado-Startups/linken) · [`mailhub`](https://github.com/Colorado-Startups/mailhub) | Open-source repositories |

## 🔒 DNS & Security Posture

| Control | State |
|---|---|
| Region zones | 7 `.co` zones, `$0` Free plan, `email_verified: true`, RUM off |
| Mail protection | 7/7 Null MX, SPF `-all`, strict DMARC, Null DKIM |
| DNSSEC | `photonmountain.co` and `spacepeak.co` active; 5 zones pending auto-DS window |

## 🎯 Project Board (`#27`) & Prioritized Queue (`P0` to `P3`)

| Priority | Status | Item | Summary |
|---|---|---|---|
| `P0` | `Todo` | [`#23`](https://github.com/Colorado-Startups/.github/issues/23) | Fix `ubuntu-slim` pin in `ci-standard` so free pools run cleanly |
| `P1` | `Todo` | [`#19`](https://github.com/Colorado-Startups/.github/issues/19), [`#9`](https://github.com/Colorado-Startups/.github/issues/9), [`#39`](https://github.com/Colorado-Startups/.github/issues/39), [`#36`](https://github.com/Colorado-Startups/.github/issues/36), [`#34`](https://github.com/Colorado-Startups/.github/issues/34) | `ci-pool` meter, `.github` org goals, private quality reader secret, Claude settings, PR AI security review |
| `P2` | `Todo` | [`#10`](https://github.com/Colorado-Startups/.github/issues/10), [`#6`](https://github.com/Colorado-Startups/.github/issues/6), [`#27`](https://github.com/Colorado-Startups/.github/issues/27), [`#30`](https://github.com/Colorado-Startups/.github/issues/30), [`#35`](https://github.com/Colorado-Startups/.github/issues/35), [`#33`](https://github.com/Colorado-Startups/.github/issues/33), [`#37`](https://github.com/Colorado-Startups/.github/issues/37), [`#32`](https://github.com/Colorado-Startups/.github/issues/32) | `.github-private` goals, `cloud-test` empty repo check, security policy, action pins, workflow filters, health checklist, PR shape, trim long docs |
| `P3` | `Todo` | [`#29`](https://github.com/Colorado-Startups/.github/issues/29), [`#38`](https://github.com/Colorado-Startups/.github/issues/38), [`#28`](https://github.com/Colorado-Startups/.github/issues/28) & [`#45`](https://github.com/Colorado-Startups/.github/issues/45) (off board) | Bastion issue forms, lagging doc refresh, archive unused labels, `quality/*.json` board notes |
| `P1` | `Done` | [`#42`](https://github.com/Colorado-Startups/.github/pull/42), [`#18`](https://github.com/Colorado-Startups/.github/issues/18), [`#24`](https://github.com/Colorado-Startups/.github/issues/24) | Six-state 2026 proofs & 6-region map in `profile/README.md` (`a967a6f`); Quality page shipped |
| `P2` | `Done` | [`#44`](https://github.com/Colorado-Startups/.github/pull/44) / [`#43`](https://github.com/Colorado-Startups/.github/issues/43), [`#31`](https://github.com/Colorado-Startups/.github/issues/31) / [`#40`](https://github.com/Colorado-Startups/.github/pull/40) | Brand navy Mermaid in `README.md` (`2bb6be2`) + Wiki/Board `#27` links; code areas Mermaid + table |

Board: [`Project #27`](https://github.com/orgs/Colorado-Startups/projects/27) (org members) · [Org profile](https://github.com/Colorado-Startups)
