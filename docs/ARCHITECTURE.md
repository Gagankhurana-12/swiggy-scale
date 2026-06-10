# ARCHITECTURE REDESIGN

## Current Architecture

```
                Users
                   |
             Internet
                   |
         Node.js Monolith
              (1 Server)
                   |
             PostgreSQL
```

Weaknesses:

* Failure 1: DB pool exhaustion
* Failure 2: Event loop saturation
* Failure 3: Payment amplification
* Failure 5: Static asset saturation

---

# New Architecture

```
                  Users
                     |
                CloudFront
         (Static Assets, Images)
                     |
                     |
           Application Load Balancer
      SSL | Health Checks | Routing
                     |
    ----------------------------------
    |         |         |           |
  Node      Node      Node       Node
   App       App       App        App
    |         |         |           |
    ----------Redis Cache-----------
                |
            PgBouncer
                |
      ------------------------
      |                      |
 PostgreSQL             Read Replica
  Primary               Read Replica
      |
      |
    SQS Queue
      |
Payment Workers
      |
   Razorpay
```

---

# Auto Scaling

Baseline:

4 Node Instances

Scale Trigger:

CPU > 60%

Request Count > 5000

Scale To:

20+ Instances

---

# Cache Strategy

Redis:

Restaurant Lists → TTL 5 min

Menus → TTL 10 min

Coupons → TTL 30 sec

User Sessions → TTL 24 hr

---

# Component Justification

| Component       | Failure Prevented          | How                             |
| --------------- | -------------------------- | ------------------------------- |
| CloudFront      | NIC Saturation             | Serves static content from edge |
| ALB             | Single Node Failure        | Distributes traffic             |
| Auto Scaling    | Event Loop Saturation      | Adds capacity automatically     |
| Redis           | DB Exhaustion              | Reduces DB reads                |
| PgBouncer       | Connection Pool Exhaustion | Reuses connections              |
| Read Replicas   | Read Pressure              | Separates reads from writes     |
| SQS             | Payment Amplification      | Async payment processing        |
| Payment Workers | Payment Delays             | Isolated background processing  |
