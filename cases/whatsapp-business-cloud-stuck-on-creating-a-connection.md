---
layout: default
title: "WhatsApp Business Cloud stuck on “Creating a connection…”"
platform: "Make.com"
severity: "CRITICAL"
status: "Resolved"
date: 2026-12-11
tags: ["make", "critical-incident", "production-fix", "post-mortem", "verified-resolution"]
slug: "whatsapp-business-cloud-stuck-on-creating-a-connection"
---

# WhatsApp Business Cloud stuck on “Creating a connection…”


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `Make.com`
- **Incident Severity**: `CRITICAL`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-11T08:21:19.741202`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

This hang happens when Meta's Embedded Signup script (`connect[.]facebook[.]net`) gets blocked before the OAuth modal can initialize. Even on clean browser profiles, Edge Tracking Prevention (defaulting to Balanced) and Chrome third-party cookie partitioning prevent Make from receiving the `window.postMessage` handshake on `eu2.make[.]com`.

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
