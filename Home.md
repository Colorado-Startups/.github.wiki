# 🏛️ Colorado Startups Org (.github) Wiki

```mermaid
flowchart TB
  GH[".github org hub"] --> PROF["profile/README.md"]
  GH --> CT["cloud-test"]
  GH --> CP["ci-pool"]
  GH --> WT["workflow-templates"]
  GH --> Q["quality/"]
  CT --> R24["24 active repos"]
  CP --> R24
  WT --> R24
  PROF --> REG6["Locked 6-region system"]
  classDef hub fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  classDef tool fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef live fill:#ECFDF5,stroke:#059669,color:#065F46
  class GH hub
  class PROF,CT,CP,WT,Q tool
  class R24,REG6 live
```

## 📊 KPIs

| Surface | Purpose |
| --- | --- |
| `profile/README.md` | Organization profile |
| `cloud-test` | Shared cloud testing |
| `ci-pool` | Shared CI pool |
| `workflow-templates` | Reusable workflow starts |
| `quality/` | Shared quality assets |

## 🧭 Architecture and Anchors

| Region | Domain |
| --- | --- |
| Photon Mountain | `photonmountain.co` |
| Fusion Canyon | `fusioncanyon.co` |
| Space Peak | `spacepeak.co` |
| Genome Basin | `genomebasin.co`; `biosciencebasin.co` 301 redirect |
| Aero Plateau | `aeroplateau.co` |
| Therma Mesa | `thermamesa.co` |

## 🔒 DNS and Security Posture

| Control | State |
| --- | --- |
| Region zones | 7 `.co` zones, `$0` Free, `email_verified: true`, RUM off |
| Mail protection | 7/7 Null MX, SPF `-all`, strict DMARC, Null DKIM |
| DNSSEC | `photonmountain.co` and `spacepeak.co` active; 5 zones pending auto-DS in 1 to 2 days |

## 🎯 Priority-Ordered Issues and Project Board

| Priority | Item | State |
| --- | --- | --- |
| `P0` | `#23` | CI ubuntu-slim free pool bug |
| `P1` | `#19` | ci-pool meter |
| `P1` | `#18` | Update `profile/README.md` to 6 regions and crests |
| `P1` | `#9` | `.github` org goals |
| `Done/P1` | `#24` | Quality, Speed, Consumption page shipped |
| Project | `#27` | 11 priority-ordered items |

## 🔗 Quick Links

| Destination | Link |
| --- | --- |
| Project `#27` | https://github.com/orgs/Colorado-Startups/projects/27 |
| Repository | https://github.com/Colorado-Startups/.github |
| Organization | https://github.com/Colorado-Startups |
| Live site | https://coloradostartups.org |
