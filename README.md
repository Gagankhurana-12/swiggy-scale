# Swiggy Scale Simulation

A site reliability engineering analysis of a Swiggy-like food delivery platform preparing for an India vs Pakistan World Cup Final traffic surge.

## Scenario

SwiftEats currently operates on a monolithic architecture:

* Single Node.js Express server
* Single PostgreSQL database
* No cache
* No CDN
* No load balancing
* No auto-scaling
* Synchronous payment processing

A 50% discount campaign is sent to 180 million users before the World Cup Final.

Expected CTR: 8%

Expected users opening app: 14.4 million

The objective is to determine whether the current system survives the event and design a scalable replacement architecture.

---

## Repository Contents

| Document           | Purpose                                                  |
| ------------------ | -------------------------------------------------------- |
| FAILURE-CASCADE.md | Capacity analysis, RPS calculations, and failure cascade |
| ARCHITECTURE.md    | Redesigned scalable architecture                         |
| COST-ESTIMATE.md   | AWS infrastructure cost estimates                        |
| RUNBOOK.md         | Incident response runbook for on-call engineers          |

---

## Key Findings

* Peak traffic exceeds 1.4 million requests per second.
* PostgreSQL connection pool exhausts within seconds.
* Synchronous payment calls amplify database pressure.
* Single Node.js process becomes CPU and memory bound.
* Static assets compete with APIs due to lack of CDN.

---

## Architecture Overview

The redesigned system introduces:

* CloudFront CDN
* Application Load Balancer
* Auto-scaling Node.js application tier
* Redis cache layer
* PgBouncer connection pooling
* PostgreSQL primary with read replicas
* SQS payment queue
* Dedicated payment workers

This architecture removes single points of failure and enables horizontal scaling.

---

## Technologies Covered

* Node.js
* PostgreSQL
* Redis
* AWS EC2
* AWS RDS
* AWS CloudFront
* AWS SQS
* AWS ELB
