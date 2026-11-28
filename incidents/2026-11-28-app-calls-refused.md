---
title: Actions in connected apps are refused
impact: major
services: api, gateway
started: 2026-11-28T05:09Z
resolved: 2026-11-28T05:56Z
---
From 05:09 to 05:56 UTC, every action your agents and tafs took in connected apps, such as Qonto and Stripe, was refused before it reached the app. Nothing was sent to an app, and no action went through by mistake. A change to how KIFF classes each action added a value that a later check didn't expect, and that check refused the call. We fixed the check, and we now test every change to this path end to end, with real calls through the whole chain, before it ships.

## 2026-11-28T07:06Z Resolved
Scheduled runs at 07:00 UTC reached their apps normally. Actions in connected apps work as usual.

## 2026-11-28T06:05Z Monitoring
A fix was deployed at 05:56 UTC. Actions in connected apps are accepted again; we're confirming it with the next scheduled runs.

## 2026-11-28T05:35Z Identified
Since 05:09 UTC, actions your agents and tafs take in connected apps, such as Qonto and Stripe, are refused before they reach the app. Nothing is sent to the app, and no action goes through by mistake. We've found the cause and are deploying a fix.
