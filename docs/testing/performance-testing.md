# Performance Testing

Check that the system meets its targets under real load, and catch slowdowns before users do.

## Set targets

Agree on targets before testing, ideally in the spec:

| Endpoint or job | p95 latency | p99 latency | Error rate | Throughput |
|-----------------|-------------|-------------|------------|------------|
| _Example: login_ | _200 ms_ | _500 ms_ | _0.1%_ | _100 per second_ |

## Types of test

| Test | Question | When |
|------|----------|------|
| **Load** | Does it meet targets at expected traffic? | Before major releases |
| **Stress** | Where does it break, and does it recover? | Before scaling up |
| **Spike** | Can it handle a sudden jump? | Before launches or events |
| **Soak** | Does it slow down or leak over hours? | After major changes |

Common tools are k6, Locust and JMeter.

## Run a test

1. Use an environment that is close to production. Never load test production or a third party without permission.
2. Use realistic data volumes and user behavior.
3. Record a baseline.
4. Raise the load in steps, watching latency, errors, CPU, memory and the database.
5. Change one thing at a time, then test again.
6. Save the results with the version and settings used.

Investigate before releasing if p99 latency gets more than 10% worse, throughput drops more than 5%, or a target is missed.

## Find the bottleneck

Measure before optimizing. Check in this order:

1. **Database:** slow queries, missing indexes, one query per row, exhausted connections
2. **External calls:** missing timeouts, or calls that could run in parallel
3. **Application:** CPU hot spots, memory growth, blocking work
4. **Payloads:** missing pagination or compression
5. **Infrastructure:** too few instances or scaling that starts too late

Caching helps with repeated reads, but fix slow queries first.

## Before release

- [ ] Targets met at expected peak load
- [ ] No memory growth in a soak test
- [ ] Scaling tested, if used
- [ ] Alerts set for the same targets
