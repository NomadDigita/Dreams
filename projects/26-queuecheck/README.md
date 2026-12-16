# 26 • QueueCheck

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Queue pulse

Start a private timer, then see a venue timeline pulse as independently reported waits arrive or expire. Let users inspect how many reports support the estimate.

### Implementation strategy

Use an event-time window with server timestamps. Deduplicate reports, separate service queues and recompute on expiry even during silence. Keep the public stream aggregated. Label biased samples and show a last-updated time.

### Failure rehearsal

When the oldest of five reports expires, the number vanishes immediately. A venue with no connection displays a stale state. A paused tab recalculates on resume.

## Product specification

## How long have people actually waited here today?

Choose a venue and service. View recent completed waits, start a personal timer and optionally submit the elapsed time.

## Core record

venueId · serviceId · startedAt · endedAt · waitMinutes · state · observedAt

## Rules for the first release

Calculate the median of distinct approved reports ending in the past hour. Require five reports, show age and count and separate ongoing waits. Exclude emergency triage and personal case details.

## Acceptance scenarios

5, 10, 15, 20 and 100 minutes yield 15. Four reports show insufficient data. Never display missing data as zero.

## Sharing and pilot measurement

Share a venue link with live freshness checks. Measure absolute error against the next completed wait. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Pilot recurring patterns by weekday once coverage is sufficient.

## Engineering and operations

Use a TypeScript client with a server API, Postgres and private object storage where files are needed. Scope signed-in writes to the owner. Anonymous participation needs a scoped session. Enforce checks on the server. Never expose privileged credentials in the browser. Separate public projections from private records. Delivery and matching details stay private.

Implement create, read, withdraw and report actions with opaque IDs. Validate payloads, limit submission rates and use idempotency keys on retries. Store timestamps in UTC. Apply unique constraints inside transactions. Public contributions require review before display. Expose only approved fields. Provide a moderation queue, reasons for rejection and an appeal route.

Test with two users and a reviewer. Verify cross-account isolation, duplicate submissions, withdrawal and interrupted jobs. Define deletion deadlines for originals, derived files, logs and backups before the pilot. Limit operational logs to IDs and state changes. Pause writes or deliveries during incidents. Check queued work before resuming. Budget for moderation, storage, traffic and recovery drills.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “How long have people actually waited here today?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
