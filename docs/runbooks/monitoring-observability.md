# Monitoring Runbook

What to measure, when to alert, and what to log.

## Links

| What | Where |
|------|-------|
| Dashboards | _fill in_ |
| Logs | _fill in_ |
| Traces | _fill in_ |
| Alerts and on-call schedule | _fill in_ |

## What to measure

- **Traffic:** requests per second
- **Errors:** share of requests that fail, by endpoint
- **Latency:** p50, p95 and p99
- **Saturation:** CPU, memory, disk and connections
- **Dependencies:** database, queue and external service latency and errors
- **Business:** the actions users come to complete, such as signups or orders

Start with one dashboard that shows these and marks each deployment.

## Alerts

Page someone only when users are affected and a person needs to act now. Every alert should link to a runbook.

| Severity | Example | Response |
|----------|---------|----------|
| **Critical** | Service down, data loss, security incident | Page now |
| **High** | Errors above 5% for 5 minutes, p99 at twice the target | Page now |
| **Medium** | Errors above 1%, disk 85% full | Next working day |
| **Low** | Slow trend toward a limit | Weekly review |

Remove or tune alerts that people ignore. When one fires, follow the [on-call runbook](on-call.md).

## Reliability target

Pick a target and use it to decide how much risk to take. For example, 99.9% over 30 days allows about 43 minutes of downtime.

- **Target:** _fill in_
- When most of the allowance is left, release as normal.
- When it is nearly used up, pause risky releases and work on stability.

## Logs

- Use structured logs, such as JSON, with a timestamp, level, service, version and request ID.
- Never log passwords, tokens, full card numbers or unnecessary personal data.
- Limit who can read production logs, and decide how long to keep them: _fill in_

| Level | Use for |
|-------|---------|
| Error | Something failed and needs attention |
| Warn | Unexpected but handled, such as a retry |
| Info | Important events, such as startup or a completed order |
| Debug | Detail for development, usually off in production |

## Traces

If a request crosses several services, pass a trace ID through all of them. [OpenTelemetry](https://opentelemetry.io/) works with most tools.

## Health checks

| Check | Passes when | If it fails |
|-------|-------------|-------------|
| **Liveness** | The process is running | Restart it |
| **Readiness** | It can serve requests | Stop sending traffic |

Don't check external dependencies in the liveness check, or an outage elsewhere will restart your service repeatedly.
