---
layout: default
title: "Get row works in node test but fails in full test run (\"No rows found\")"
platform: "Baserow"
severity: "CRITICAL"
status: "Resolved"
date: 2026-11-29
tags: ["baserow", "critical-incident", "production-fix", "post-mortem", "verified-resolution"]
slug: "get-row-works-in-node-test-but-fails-in-full-test-run-no-rows-fou"
---

# Get row works in node test but fails in full test run ("No rows found")


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `Baserow`
- **Incident Severity**: `CRITICAL`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-11-29T10:20:53.123866`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

When a node test succeeds but a full test run fails with "No rows found", the dynamic token is almost always evaluating to `null`, `undefined`, or an empty string at runtime. Node tests execute against the cached schema captured during setup, whereas full runs evaluate the live webhook payload where DocuSeal may nest the ID under a different path (such as `data.submission.id` instead of `data.id`). Additionally, if your Baserow field is...

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
