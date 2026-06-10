# INCIDENT RUNBOOK

# STEP 1 — DETECT

| Metric          | Threshold | Severity |
| --------------- | --------- | -------- |
| CPU Utilization | >80%      | Warning  |
| CPU Utilization | >90%      | Critical |
| DB Connections  | >80       | Warning  |
| DB Connections  | >95       | Critical |
| Redis Hit Rate  | <70%      | Warning  |
| Queue Depth     | >50,000   | Critical |
| Error Rate      | >5%       | Critical |
| Latency P95     | >2 sec    | Critical |

---

# STEP 2 — TRIAGE

1. Check Error Rate.

If >5%:
Check DB Connections.

2. If DB Connections >95:

Root Cause:
Pool Exhaustion

Go to Response A.

3. If CPU >90%:

Root Cause:
Compute Saturation

Go to Response B.

4. If Queue Depth High:

Root Cause:
Payment Backlog

Go to Response C.

5. If Cache Hit Rate Drops:

Root Cause:
Redis Issue

Go to Response D.

---

# STEP 3 — RESPOND

## A — DB Pool Exhaustion

Action:

Increase PgBouncer Pool

Scale Read Replicas

Success:

Connections <80

Within 10 minutes

Team:

Database On-call

#db-alerts

---

## B — Compute Saturation

Action:

aws autoscaling set-desired-capacity

Increase instance count.

Success:

CPU <60%

Within 15 minutes

Team:

Platform Engineering

#platform-alerts

---

## C — Payment Queue Backup

Action:

Increase Worker Count

Drain SQS Queue

Success:

Queue depth decreases

Within 20 minutes

Team:

Payments Team

#payments-alerts

---

## D — Redis Failure

Action:

Failover Redis

Restart Cache Nodes

Success:

Hit Rate >80%

Within 10 minutes

Team:

Platform Team

#cache-alerts

---

# STEP 4 — ROLLBACK

Rollback Criteria:

* Error rate >20%
* New deployment identified

Command:

kubectl rollout undo deployment/swifteats-api

Warning:

Never rollback database schema.

Rollback application only.

---

# STEP 5 — POSTMORTEM

## Incident Summary

Describe incident.

---

## Timeline

List events chronologically.

---

## Root Cause

Explain triggering condition.

---

## User Impact

Users affected.

Revenue impact.

---

## What Worked

Successful mitigations.

---

## Action Items

| Action | Owner | Due Date |
| ------ | ----- | -------- |
|        |       |          |

Every action item must have an owner and target date.
