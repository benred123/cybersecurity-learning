# Homelab operations: monitoring and incident recovery

**Status:** Implemented and tested in a personal environment, December 2026.

## Objective

Improve the reliability of self-hosted Linux services and gain practical experience of monitoring, troubleshooting and service restoration. This extends the [November infrastructure project](2026-11-homelab-infrastructure.md).

## Monitoring implementation

- Built a service-health dashboard (REDVUE Mission Control) and a collector that checks selected services every five minutes.
- Retained current status and historical observations so service availability can be reviewed over time.
- Used Docker health and status information, application logs and network connectivity checks to investigate service failures.
- Kept administrative access separate from publicly accessible services through the existing VPN and access configuration.

The dashboard monitors service availability; it is not a production SIEM or a full security detection platform.

## Incident case study

A power and network disruption took the personal environment offline while a remote client was being set up.

| Stage | Action |
| --- | --- |
| Identify | Checked whether the internet connection, local network equipment and the host were operating. |
| Diagnose | Established that equipment had lost power and that upstream connectivity needed to be restored before troubleshooting applications. |
| Recover | Restored the network and the Ubuntu host, then checked and restarted affected containers as needed. |
| Verify | Confirmed remote management was reachable again and tested service availability and client playback. |

## Lessons and follow-up

- A failed application endpoint does not necessarily mean the application itself has failed. Check power, network, host and service layers in order.
- Health checks and historical status records make it easier to distinguish an isolated service fault from a wider outage.
- Next steps: formalise a recovery checklist, add notification thresholds and repeat recovery checks periodically.

No private IP addresses, hostnames, credentials, internal topology or user information are published here.
