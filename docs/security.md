# RunAssist — Security and Privacy

Status: Draft v0.1 · Related: [sad.md](sad.md) · [risks.md](risks.md)

## 1. Exposure model

A public IP does not require public service ports. The Hetzner VM has outbound connectivity and denies all unsolicited inbound traffic.

| Path | Mechanism |
|---|---|
| Public API | Cloudflare edge → Cloudflare Tunnel (`cloudflared`, outbound) → FastAPI |
| Voice media | Client ↔ LiveKit Cloud; agent connects outbound to LiveKit |
| Administration | Tailscale (WireGuard) for SSH, VS Code Remote SSH, DB admin |

### 1.1 Cloudflare Tunnel

`cloudflared` holds an outbound encrypted connection to Cloudflare. API requests pass through edge and tunnel; FastAPI is never directly exposed. Apply DDoS protection, WAF and rate limiting subject to plan capabilities. The API still requires authentication and authorization.

### 1.2 Private administration

Tailscale for all admin access. Cloudflare Zero Trust is an alternative. **Verify private SSH and recovery-console access before closing public SSH.**

### 1.3 Firewall

Deny unsolicited inbound IPv4 and IPv6 using Hetzner Cloud Firewall; allow necessary outbound and stateful return traffic.

| Port | Service | Public access |
|---|---|---|
| 22 | SSH | Blocked |
| 80 / 443 | HTTP / HTTPS | Blocked |
| 8000 | FastAPI | Blocked |
| 5432 | PostgreSQL | Blocked |
| 6379 | Redis (if required) | Blocked |
| 7880 | LiveKit signaling | Blocked |
| 7881 / 7882 | WebRTC TCP / UDP | Blocked |
| 3478 | TURN | Blocked |

Do not publish internal Docker service ports — Docker-published ports can bypass conventional UFW rules.

### 1.4 WebRTC risk (why media is managed)

WebRTC encrypts media, but exposed media ports remain open to UDP floods, connection exhaustion, malformed packets, software vulnerabilities and TURN abuse. On a shared VM, exhaustion also takes down API and database. Managed media removes direct media exposure from the core server — not all application risk. If self-hosting later, use a separate media VM.

## 2. Controls

| Area | Measure |
|---|---|
| Authentication | OAuth2 / OIDC |
| Authorization | Validate every protected endpoint |
| API protection | WAF, IP and user rate limits, request size limits |
| AI consumption | Per-user quotas |
| Voice access | Short-lived room-scoped JWTs |
| Sessions | Configurable per-user concurrency limits |
| SSH | Keys only; no passwords, no direct root login |
| Database | Private Docker network |
| Containers | Non-root where supported; resource limits |
| OS | Automatic security updates |
| Secrets | Protected deployment credentials |
| Backups | Encrypted off-server copies; restoration tested |
| Accounts | MFA |
| Monitoring | Application and infrastructure alerts |

## 3. Privacy and GDPR

Health measurements, GPS tracks and voice data raise GDPR and privacy considerations. Investigate provider retention, international transfers, EU residency, consent and data minimization.

> **[SA]** The vision defers this to "before commercial launch". That is too late: these obligations start with the first external tester, because HR, location and voice recordings of real people are sent to third-party processors (STT, TTS, LLM, media). Minimum for Phase 4: explicit consent, a data-processing agreement and retention setting per provider, and a deletion path. See [OI-10](risks.md#2-open-issues-sa).

> **[SA]** Safety behaviour (warning signs, when to advise stopping) should be deterministic rules with scripted wording, not LLM improvisation. See [OI-11](risks.md#2-open-issues-sa).

> **[SA]** No identity provider is chosen. See [OI-9](risks.md#2-open-issues-sa).
