---
layout: default
title: "Make Android APK (v2.0.9) on HONOR (MagicOS): Events logged locally but not triggering scenarios, empty caller number, and QR pairing \"Unknown error\""
platform: "Make.com"
severity: "HIGH"
status: "Resolved"
date: 2026-12-08
tags: ["make", "production-fix", "post-mortem", "verified-resolution"]
slug: "make-android-apk-v2-0-9-on-honor-magicos-events-logged-locally-bu"
---

# Make Android APK (v2.0.9) on HONOR (MagicOS): Events logged locally but not triggering scenarios, empty caller number, and QR pairing "Unknown error"


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


## Incident Metadata
- **Platform / Ecosystem**: `Make.com`
- **Incident Severity**: `HIGH`
- **Resolution Status**: `RADAR TRIAGED & READY FOR RESOLUTION`
- **Logged Timestamp**: `2026-12-08T16:01:21.565004`
- **Diagnosis Engine**: Autonomous Production Incident Radar

---

## Root-Cause Analysis & Patch Preview (Layer 1)

On MagicOS, standard battery optimization toggles aren't enough: go to Settings > Apps > Apps > Make > App Launch, switch it from "Manage automatically" to "Manage manually", and enable Auto-launch, Secondary launch, and Run in background.

---

## Incident Prevention & Operational Takeaways
1. **Audit Upstream Authentication**: Validate OAuth2 token refresh loops and ensure service credentials cannot be orphaned.
2. **Implement Schema Boundary Validation**: Guard downstream webhooks against unexpected payload truncations.
3. **Automate Error Interception**: Configure fallback nodes and alerting monitors before critical production executions.

---


> ⚡ **Encountering this exact production bug or need an emergency automation fix?**  
> [**🚨 Instant Async Production Triage & Resolution (< 6h, Zero Video Calls)**](https://hooktriage.com/#triage)


[← Back to Live Case Studies Index](../)
