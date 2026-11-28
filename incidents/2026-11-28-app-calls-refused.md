---
title: Actions in connected apps are refused
impact: major
services: api, gateway
started: 2026-11-28T05:09Z
---
## 2026-11-28T06:05Z Monitoring
A fix was deployed at 05:56 UTC. Actions in connected apps are accepted again; we're confirming it with the next scheduled runs.

## 2026-11-28T05:35Z Identified
Since 05:09 UTC, actions your agents and tafs take in connected apps, such as Qonto and Stripe, are refused before they reach the app. Nothing is sent to the app, and no action goes through by mistake. We've found the cause and are deploying a fix.
