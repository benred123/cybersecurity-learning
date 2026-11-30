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
Connectivity, HTTP responses and certificate renewal checks were observed during setup. Next steps: document asset inventory, review firewall rules, test backups and develop monitoring and incident-response procedures.

Private addresses, credentials and deployment identifiers are intentionally omitted.
