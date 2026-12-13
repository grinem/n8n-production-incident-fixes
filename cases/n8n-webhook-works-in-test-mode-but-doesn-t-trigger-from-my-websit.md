---
layout: default
title: "N8n webhook works in test mode but doesn’t trigger from my website"
platform: "n8n"
severity: "MEDIUM"
status: "Resolved"
date: 2026-12-13
tags: ["n8n", "production-fix", "post-mortem", "verified-resolution"]
slug: "n8n-webhook-works-in-test-mode-but-doesn-t-trigger-from-my-websit"
---

# N8n webhook works in test mode but doesn’t trigger from my website


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `n8n`
- **Incident Severity**: `MEDIUM`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-13T16:01:33.683291`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

In n8n, a 404 on a POST request indicates either the workflow is currently toggled off (inactive) or the client is still targeting the ephemeral `/webhook-test/` endpoint instead of `/webhook/`. When calling n8n directly from client-side browser JavaScript, seeing an OPTIONS preflight in the Network tab without a subsequent POST points directly to a CORS failure, because the browser aborts the request before ...

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
