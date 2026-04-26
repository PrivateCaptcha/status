---
title: Postgres upgrade to version 18
date: 2026-04-26 22:00:00
resolved: true
resolvedWhen: 2026-04-26 22:05:00
# You can use: down, disrupted, notice
severity: disrupted
affected:
  - API
section: issue
---

Postgres has been upgraded from 17 to 18 and during the upgrade time all API nodes were in read-only mode.