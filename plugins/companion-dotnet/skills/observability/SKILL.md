---
name: observability
description: Logging, tracing, metrics, health checks and resilience (retries, timeouts, circuit breakers, idempotency, error recovery) for .NET apps and SQL jobs, plus data provenance, retention and audit trails. Use when adding logging, diagnosing production issues, "retry", "timeout", "audit log", "health check", "resilience".
---

# Observability and resilience

## Logging
- Use the logger the project already has (`ILogger<T>`, Serilog, NLog, log4net); don't add a second one.
- Structured templates: `_log.LogWarning("Fee posting failed for {StudentId} in {SchoolId}", id, school)`; no string interpolation.
- Levels: Error = needs action; Warning = recovered or unexpected; Information = business events (payment posted, import finished); Debug off in production.
- One log per failure at the boundary that handles it (controller filter, job runner), with the exception object, not `ex.Message`.
- Correlation: a request or job ID in every entry (scope or enricher); return it in error pages so users can quote it.
- Never log passwords, tokens, card or bank numbers, or full personal records; mask IDs where policy needs it.
- .NET Framework MVC: a global `HandleErrorAttribute`/`Application_Error` that logs and shows a friendly page; `customErrors` on in production.

## Tracing and metrics
- .NET: OpenTelemetry (or Application Insights if already used) for HTTP, SQL and outgoing calls; name spans after the business operation.
- Track the few numbers that matter: request rate, error rate, latency p95, queue length, job duration, DB pool usage.
- Health checks: `/health` (liveness) and a readiness check that pings the DB and critical dependencies, without leaking details.

## Resilience
- **Timeouts** on every outgoing call (HttpClient, SQL `CommandTimeout`, external APIs); never infinite.
- **Retries** only for transient faults (timeouts, 5xx, 429, SQL deadlock 1205, transient connection errors), with exponential backoff and jitter, at most ~3 attempts, and only for idempotent operations. .NET 8+: `Microsoft.Extensions.Http.Resilience`; earlier: Polly. EF Core: `EnableRetryOnFailure`.
- **Idempotency** for payments, postings and imports: an idempotency key or unique constraint so a retry can't double-post.
- **Circuit breaker or fallback** for flaky dependencies (SMS, payment gateway): fail fast, queue for later, tell the user.
- **Jobs and imports**: process in batches with checkpoints; resume from the last checkpoint; failed rows go to an error table with the reason instead of failing the whole run.
- `HttpClient` through `IHttpClientFactory` (or one static instance on .NET Framework), never one per request.

## Data provenance, retention and audit
- Audit trail for sensitive changes (fees, marks, attendance, permissions): who, when, old → new value, source (UI, import, API). Temporal tables or an audit table, written in the same transaction.
- Provenance on imported data: source file or system, batch ID, imported at.
- Retention: define per table (logs, audit, archives); purge or archive in batches with a job, never one giant DELETE.
- Access: least privilege for app and job logins; log permission changes.

## Diagnosing with it
Start from the correlation ID or timestamp, grep the logs with a little context, follow the trace, then reproduce (`debugging`).
