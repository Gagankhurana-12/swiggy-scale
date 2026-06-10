# AWS COST ESTIMATE

## Baseline

### EC2

4 × t3.large

$0.0832/hr × 720 × 4

= $239.61

---

### RDS PostgreSQL

db.r6g.large

$0.252/hr × 720

= $181.44

---

### Read Replicas

2 × db.r6g.large

= $362.88

---

### Redis

cache.r6g.large

$0.138/hr × 720

= $99.36

---

### ALB

≈ $25/month

---

### CloudFront

≈ $150/month

---

### SQS

≈ $10/month

---

# Baseline Total

≈ $1,068/month

≈ ₹89,000/month

---

# Peak Event Cost

Additional Node Instances:

16 × t3.large

4 Hours

0.0832 × 16 × 4

= $5.32

---

Extra CloudFront Transfer

≈ $50

---

Additional Queue Processing

≈ $5

---

Peak Event Cost

≈ $60

≈ ₹5,000

---

# ROI Analysis

Outage Cost:

₹4.2 Crore/minute

45 Minute Outage:

₹189 Crore

Infrastructure Cost:

~₹89,000/month

Conclusion:

Preventing even a few seconds of downtime generates significantly higher value than the entire monthly infrastructure cost.
