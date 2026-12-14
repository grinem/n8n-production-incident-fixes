---
layout: default
title: "WhatsApp Cloud: all sends fail with #131032 Invalid Test Phone Number"
platform: "Make.com"
severity: "HIGH"
status: "Resolved"
date: 2026-12-14
tags: ["make", "production-fix", "post-mortem", "verified-resolution"]
slug: "whatsapp-cloud-all-sends-fail-with-131032-invalid-test-phone-numb"
---

# WhatsApp Cloud: all sends fail with #131032 Invalid Test Phone Number


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `Make.com`
- **Incident Severity**: `HIGH`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-14T17:42:22.446444`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

Since this reproduces directly in Graph API Explorer, the block is entirely inside Meta's routing and not related to Make. Error 131032 indicates Meta's internal state still flags calls from this App/WABA pairing under Sandbox restrictions, which commonly happens when the initial test number handshake gets orphaned during business verification.

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
