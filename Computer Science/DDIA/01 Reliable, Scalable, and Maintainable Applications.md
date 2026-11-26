---
date: 2026-09-20
type: concept
book: DDIA
chapter: "01"
section: "1.1–1.3 Foundations"
tags: [ddia, distributed-systems, reliability, scalability, maintainability]
---

# Reliable, Scalable, and Maintainable Applications

Modern applications are **data-intensive**, not compute-intensive — the challenge is storing, processing, and moving huge amounts of data reliably, not doing complex math.

**The Intuition:** Think of a data system like a city's infrastructure. **Reliability** means the roads don't collapse when traffic doubles. **Scalability** means you can handle more cars by adding lanes (vertical) or new routes (horizontal). **Maintainability** means different crews (devs, ops) can work on the city without destroying each other's work.

## Three Properties of Data Systems

### 1. Reliability

The system should **continue to work correctly** even when things go wrong (hardware faults, software bugs, human error).

**What "correctly" means:** The app performs the function the user expects. Not just "doesn't crash" — but produces the right results.

**Types of faults:**

| Fault Type | Example | Mitigation |
|------------|---------|------------|
| Hardware fault | Disk failure, RAM bit-flip | Redundancy (RAID, replicas) |
| Software bugs | Race condition, memory leak | Testing, careful design |
| Human error | Wrong config deployed, accidental delete | Slow rollouts, backups, audit logs |

**Key insight:** You can't prevent all faults — you design systems that **tolerate** them. Fault tolerance ≠ fault prevention.

> **Common traps:**
> - Assuming hardware is reliable enough (it's not at scale)
> - "It works on my machine" ≠ reliable in production
> - Ignoring human error as a fault source

### 2. Scalability

As the system grows (more data, traffic, complexity), does it still meet performance requirements?

**Measuring load:** Use the right metric for your system — requests/sec, read/write ratio, latency percentiles, cache hit rate.

**Measuring performance:**

| Metric | Definition | Gotcha |
|--------|------------|--------|
| Throughput | Operations per second | Doesn't capture latency |
| Response time | Time from request to response | Mean hides outliers |
| **P95/P99 latency** | 95th/99th percentile response time | **This is what users feel** |

**Scaling approaches:**

| Approach | How | Trade-off |
|----------|-----|-----------|
| **Vertical scaling** (scaling up) | Bigger machine (more CPU/RAM) | Has a ceiling, single point of failure |
| **Horizontal scaling** (scaling out) | More machines | Complex, needs data partitioning |

**Key insight:** Scaling is not a one-time decision — it's a continuous process. You add complexity incrementally as load grows.

> **Common traps:**
> - Optimizing throughput when the real bottleneck is latency
> - Premature horizontal scaling before vertical scaling is exhausted
> - Ignoring **skewed distributions** (hot keys, popular users)

### 3. Maintainability

The system should be easy to modify, extend, and operate by different people over time.

**Three pillars of maintainability:**

| Pillar | Meaning |
|--------|---------|
| **Operability** | Easy to keep running (monitoring, alerts, docs) |
| **Simplicity** | Easy to understand (abstraction, separation of concerns) |
| **Evolvability** | Easy to change (good abstractions, testability) |

**Key insight:** The people who design a system are not the same people who maintain it. Code must communicate intent to strangers.

> **Common traps:**
> - "Spaghetti code" that only the original author understands
> - Skipping documentation to "move faster"
> - Accumulating tech debt without a plan to pay it down

---

## Practice (try before peeking)

<details>
<summary>1. Why is "fault tolerance" different from "fault prevention"?</summary>

Prevention aims to stop faults from happening — impossible at scale. Tolerance means the system keeps working despite faults. You design for what happens when things break, not just when they work.

</details>

<details>
<summary>2. When would you choose vertical over horizontal scaling?</summary>

Vertical scaling when: data fits on one machine, simplicity matters more than ultra-high availability, or your team is small. Horizontal when: you need to survive machine failures, data/traffic exceeds one machine, or you need geographic distribution.

</details>

<details>
<summary>3. Why is P95 latency more useful than average latency for user experience?</summary>

Average hides tail latency. If 5% of requests take 10 seconds but average is 200ms, those users have a terrible experience. P95 tells you what the unluckiest users actually see.

</details>

---

**Common traps:**
- Confusing reliability with "no bugs" — it's about tolerating faults
- Optimizing average instead of percentiles
- Treating maintainability as optional when under deadline pressure

**1-line takeaway:** Design systems that stay correct when things break, grow gracefully under load, and are easy for humans to evolve.

---

**Up:** [[DDIA_Index]]
**Next:** [[02 Data Models and Query Languages]]
