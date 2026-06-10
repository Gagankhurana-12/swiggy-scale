# FAILURE CASCADE ANALYSIS

## System Under Analysis

Current Architecture:

* 1 Node.js Express Process
* 1 CPU
* 4 GB RAM
* 1 PostgreSQL Database
* max_connections = 100
* No Cache
* No CDN
* No Load Balancer
* Synchronous Razorpay Calls

---

# Section 1 — Traffic Simulation

## Notification Traffic

Total Users = 180,000,000

CTR = 8%

Users Opening App =

180,000,000 × 0.08

= 14,400,000 users

---

## API Calls Per User

Typical user journey:

1. Open homepage
2. Fetch restaurants
3. Fetch menu
4. Apply coupon
5. Create cart
6. Checkout

Average = 6 API calls

---

## Peak RPS

Formula:

Peak RPS =
(Users × Calls Per User)
/ 60

=

(14,400,000 × 6)
/ 60

=

86,400,000 / 60

=

1,440,000 RPS

---

Peak Traffic:

1.44 Million Requests Per Second

---

# Section 2 — Capacity Analysis

## PostgreSQL

Configured Limit:

max_connections = 100

Hard Stop:
101st connection waits.

---

## Node.js Capacity

Single t3.medium equivalent

Practical Capacity:

12,000–15,000 RPS

Beyond this:

* Event loop lag
* Request queue growth
* Timeouts

---

## Memory Capacity

RAM = 4GB

Average Request Context = 250KB

Maximum Safe Queue:

4GB / 250KB

≈ 16,000 queued requests

After this:

OOM Kill Risk

---

## Payment Behaviour

Payment Call Duration:

200ms – 2000ms

Average:

1 second

Database connection remains occupied during payment.

---

## DB Pool Exhaustion

Assumptions:

90% Normal Requests

10% Payment Requests

At 1,440,000 RPS:

Non-payment:

1,296,000 RPS

Payment:

144,000 RPS

Formula:

Connections Held =
(Non-Payment RPS × Query Time)
+
(Payment RPS × Hold Time)

Assume:

Query Time = 0.01s

Payment Hold Time = 1s

Connections Held:

(1,296,000 × 0.01)
+
(144,000 × 1)

=

12,960
+
144,000

=

156,960 Connections

Available:

100

Required:

156,960

Result:

Pool Exhaustion Immediate

---

# Section 3 — Failure Cascade

## Failure 1

### PostgreSQL Connection Pool Exhaustion

Severity:
CRITICAL

Trigger:

≈ 900–1000 RPS

User Impact:

* Requests hang
* 500 errors
* Checkout fails

Next Failure:

Node request queue explosion

---

## Failure 2

### Node.js Event Loop Saturation

Severity:
CRITICAL

Trigger:

15,000 RPS

User Impact:

* Slow APIs
* Request timeout
* Gateway timeout

Next Failure:

Memory pressure

---

## Failure 3

### Synchronous Payment Amplification

Severity:
HIGH

Trigger:

Any payment spike

User Impact:

* Payment pending
* Duplicate attempts
* Checkout freezes

Next Failure:

Database exhaustion

---

## Failure 4

### Promo Code Race Condition

Severity:
HIGH

Trigger:

Thousands of simultaneous coupon claims

User Impact:

* Coupon unavailable
* Incorrect discount
* Order rejection

Next Failure:

Database write contention

---

## Failure 5

### Static Asset NIC Saturation

Severity:
HIGH

Trigger:

Large image requests

User Impact:

* Blank screens
* Missing restaurant images
* Slow loading

Next Failure:

Application CPU saturation

---

# Section 4 — Incident Timeline

## T+0s

Push notification sent.

---

## T+5s

Traffic spike begins.

100,000+ RPS.

---

## T+10s

Database connection count reaches limit.

---

## T+15s

Checkout APIs begin timing out.

---

## T+20s

Node.js request queue grows rapidly.

---

## T+30s

Restaurant listings become unavailable.

---

## T+45s

Payments begin failing.

---

## T+60s

Users retry repeatedly.

Traffic doubles.

---

## T+2m

Server memory usage exceeds 90%.

---

## T+5m

OOM risk.

Application responsiveness collapses.

---

## T+10m

Social media complaints begin.

---

## T+20m

Order completion rate drops sharply.

---

## T+30m

Engineering incident declared.

SEV-1.

---

## T+45m

Revenue impact escalates.

---

## T+1h

Emergency scaling attempts begin.

---

## T+1h 30m

Partial recovery.

---

## T+2h

System stabilizes after mitigation.

Incident downgraded.
