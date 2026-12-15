---
layout: default
title: "Annual utility statement from my landlord filed under the wrong year by Mistral 7B"
platform: "n8n"
severity: "MEDIUM"
status: "Resolved"
date: 2026-12-15
tags: ["n8n", "production-fix", "post-mortem", "verified-resolution"]
slug: "annual-utility-statement-from-my-landlord-filed-under-the-wrong-y"
---

# Annual utility statement from my landlord filed under the wrong year by Mistral 7B


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `n8n`
- **Incident Severity**: `MEDIUM`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-15T16:41:23.961244`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

7B models suffer heavily from primacy bias and will grab the first prominent date token in the header if asked to decide the folder year directly. The reliable fix is to separate extraction from business logic. Have Mistral output structured JSON with explicit fields (`issue_date` and `service_period_end`) rather than deciding the filing destination. Then resolve the target year deterministically in your code step:

**Patch Preview (First 3 lines of verified fix):**
```javascript
const year = (meta.service_period_end || meta.issue_date || '').slice(0, 4);
# ... [TRUNCATED — Full production patch & verification steps locked below]
```

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
