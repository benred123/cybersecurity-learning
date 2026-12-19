# Self-hosted Linux infrastructure — November 2026

## Objective
Build and operate a personal media-service homelab while developing Linux administration, networking and security fundamentals.

## Implementation
- Ubuntu mini PC and separate Ubuntu VPS running Docker services.
- WireGuard site-to-site tunnel; verified peer handshakes and connectivity.
- UFW default-deny inbound policy with explicit service rules.
- Tailscale for restricted administrative access.
- Nginx Proxy Manager reverse proxy and HTTPS certificates via Certbot; tested renewal simulation.
- Troubleshot container connectivity, HTTP redirects and database initialization; verified service access and playback.

## Security considerations
Separate public service access from private administration, minimize exposed ports, use encrypted transport and validate configuration changes. This is a personal learning project, not an audited or production-certified security architecture.

## Evidence and next steps
Connectivity, HTTP responses and certificate renewal checks were observed during setup. December follow-up: implemented service availability monitoring and recovered the environment after a power/network disruption. See [monitoring and incident recovery](2026-12-operational-monitoring-and-incident-recovery.md). Database backup setup and initial verification are covered separately in [VAULT security and reliability](2026-12-vault-security-and-reliability.md). Next steps: formalise the asset inventory, review firewall rules periodically and test full restoration.

Private addresses, credentials and deployment identifiers are intentionally omitted.
