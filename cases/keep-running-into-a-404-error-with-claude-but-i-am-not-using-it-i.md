---
layout: default
title: "Keep running into a 404 error with claude but I am not using it in the automation. No matter what I try I can't build with the ai agent"
platform: "n8n"
severity: "HIGH"
status: "Resolved"
date: 2026-12-11
tags: ["n8n", "production-fix", "post-mortem", "verified-resolution"]
slug: "keep-running-into-a-404-error-with-claude-but-i-am-not-using-it-i"
---

# Keep running into a 404 error with claude but I am not using it in the automation. No matter what I try I can't build with the ai agent


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `n8n`
- **Incident Severity**: `HIGH`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-11T16:01:32.686987`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

That specific error comes directly from n8n's backend proxy service on Google Cloud Vertex AI, which powers the canvas "Build with AI" generator. The service is attempting to query an ungranted or misconfigured model resource (`projects/text-to-workflow/.../claude-sonnet-4-5`), which is why the error triggers even with zero Claude nodes in your workflow. Because this endpoint is...

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
