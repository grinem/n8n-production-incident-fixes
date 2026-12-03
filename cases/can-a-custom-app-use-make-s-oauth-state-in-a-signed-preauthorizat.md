---
layout: default
title: "Can a custom app use Make’s OAuth state in a signed preauthorization request?"
platform: "Make.com"
severity: "MEDIUM"
status: "Resolved"
date: 2026-12-03
tags: ["make", "production-fix", "post-mortem", "verified-resolution"]
slug: "can-a-custom-app-use-make-s-oauth-state-in-a-signed-preauthorizat"
---

# Can a custom app use Make’s OAuth state in a signed preauthorization request?


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `Make.com`
- **Incident Severity**: `MEDIUM`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-03T11:01:13.672188`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

Make handles the OAuth 2 `state` parameter strictly under the hood for CSRF protection, generating its own internal token only when compiling the browser redirect and validating that exact hash upon callback. Because of this, `state` is not exposed as a readable context variable during `preauthorize`, and Make will systematically overwrite any custom string passed to `authorize.qs.state`. If your provider sup...

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
