# RunAssist — Decision Log

Status: Draft v0.1 · Related: [sad.md](sad.md) · [risks.md](risks.md)

All entries are **proposed** preferences from the original vision, not irreversible commitments. The *Check* column is **[SA]**: what must happen before the decision is treated as settled.

| # | Topic | Current preference | Check |
|---|---|---|---|
| D-01 | Positioning | Running assistant, not coach | — |
| D-02 | Audience | Trail, ultra, endurance | — |
| D-03 | Innovation | Dynamic analysis, planning, live conversation | Sequence: [OI-13](risks.md#2-open-issues-sa) |
| D-04 | Platforms | Android and Windows Web | OI-14 |
| D-05 | Client | Flutter | Phase 0 · OI-6 |
| D-06 | Backend | Python / FastAPI | — |
| D-07 | Database | Self-hosted PostgreSQL | Backup restore test |
| D-08 | Live HR | BLE chest strap | Phase 0 (dual ANT+ / BLE) |
| D-09 | Position | Phone GPS | Phase 0 (battery, accuracy) |
| D-10 | Track | Local GPX | — |
| D-11 | Monitoring | Local deterministic engine | OI-6 (language) |
| D-12 | AI | Tool-enabled cloud LLM | OI-2 (tool execution) |
| D-13 | Media | LiveKit Cloud | OI-4 (session lifecycle, cost) |
| D-14 | Voice agent | Self-hosted LiveKit Agents | Load test |
| D-15 | STT / TTS | Deepgram / ElevenLabs candidates | Outdoor benchmark · OI-10 |
| D-16 | Wake word | Local detection | Phase 0 · OI-5 · licensing |
| D-17 | Offline | Mandatory for essential monitoring | OI-1 (tiers) |
| D-18 | Hosting | Hetzner Cloud, single VM | Verify pricing |
| D-19 | Deployment | Docker Compose | — |
| D-20 | Web hosting | Cloudflare Pages | — |
| D-21 | API connectivity | Cloudflare Tunnel | Phase 0 |
| D-22 | Administration | Tailscale | Verify recovery access first |
| D-23 | Public inbound VM ports | None | — |
| D-24 | CI/CD | GitHub Actions / GHCR | — |
| D-25 | Backups | Cloudflare R2 candidate | Restore test |
| D-26 | Initial fixed costs | ~EUR 10/month | OI-4 |
| D-27 | Validation group | 10–20 runners | OI-10 before onboarding |

**Undecided [SA]:** identity provider (OI-9) · workshop agent sandbox and framework (OI-8) · report-page generation and embedding (OI-15) · runner-profile storage · data model and sync (OI-2, OI-3) · engine language (OI-6) · LLM provider.

Still requiring validation per the vision: provider pricing, API permissions, wake-word licensing, Flutter background capabilities, hardware compatibility, latency, concurrent capacity.
