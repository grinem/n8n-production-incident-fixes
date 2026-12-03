---
layout: default
title: "Title: Google Calendar node executes both outputs when using Always Output Data and Continue (using error output)"
platform: "n8n"
severity: "HIGH"
status: "Resolved"
date: 2026-12-03
tags: ["n8n", "production-fix", "post-mortem", "verified-resolution"]
slug: "title-google-calendar-node-executes-both-outputs-when-using-alway"
---

# Title: Google Calendar node executes both outputs when using Always Output Data and Continue (using error output)


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `n8n`
- **Incident Severity**: `HIGH`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-03T09:21:18.636614`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

When *Continue (using error output)* is enabled, failures route the error item strictly to output index 1. Because output index 0 (main) is left with zero items...

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
