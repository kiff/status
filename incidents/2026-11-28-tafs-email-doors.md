---
title: Email sent to a taf's email address isn't reaching the taf
impact: partial
services: tafs
started: 2026-11-28T03:16Z
resolved: 2026-11-28T04:27Z
---
From 03:16 to 04:27 UTC, email sent to a taf's email address didn't reach the taf, and email copies of a taf's answers to account owners were delayed. It started when we moved tafs's email to a new mail service. Three faults in the new service stopped mail at different steps, and we fixed each one. No mail was lost. We've added checks that run each part as deployed, so these faults are caught before they go live.

## 2026-11-28T04:29Z Resolved
Email to a taf's email address reaches the taf again, confirmed end to end.

## 2026-11-28T04:10Z Monitoring
A fix is in place. Email sent to a taf's email address reaches the taf again; we're confirming it end to end. Email copies of a taf's answers to account owners, and reports to our team, were delayed too; the answers were always in the app.

## 2026-11-28T03:50Z Identified
Since 03:16 UTC, email sent to a taf's email address hasn't reached the taf. We've found the cause and are deploying a fix. The rest of tafs works as usual, including replies a taf sends.
