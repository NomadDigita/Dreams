# 16 • DeletedTomorrow

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Midnight wall

Watch a shared wall assemble in real time. At the UTC boundary every tile falls away and the next room opens.

### Implementation strategy

Stamp posts with server day and sequence. Subscribe by day with a cursor. Recover gaps from an approved snapshot. Use server clock offsets with expiry checks on visibility changes. Clear the view if freshness cannot be established.

### Failure rehearsal

Reconnect from yesterday after midnight. Replay an old event and confirm it is ignored. Keep drafts local until the author explicitly submits again. Check purge records independently.

## Product specification

## What would you say if the board emptied tonight?

Visitors read the current board, write up to 280 characters, preview the expiry countdown and publish under a random daily name.

## Core record

postId · dayUTC · body · alias · state · expiresAt

## Rules for the first release

Set one global midnight UTC. Return only approved unexpired posts. Enforce expiry on reads and writes, purge bodies on schedule and disable content caches. Explain screenshots and any abuse evidence retention.

## Acceptance scenarios

A post at 23:59 disappears at 00:00 even when cleanup is delayed. An offline tab hides expired content. A delayed submission asks for a new preview.

## Sharing and pilot measurement

Share the board URL with time left. Measure next-day returns in a consenting panel. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add an optional rotating daily question.

## Engineering and operations

Use a TypeScript client with a server API, Postgres and private object storage where files are needed. Scope signed-in writes to the owner. Anonymous participation needs a scoped session. Enforce checks on the server. Never expose privileged credentials in the browser. Separate public projections from private records. Delivery and matching details stay private.

Implement create, read, withdraw and report actions with opaque IDs. Validate payloads, limit submission rates and use idempotency keys on retries. Store timestamps in UTC. Apply unique constraints inside transactions. Public contributions require review before display. Expose only approved fields. Provide a moderation queue, reasons for rejection and an appeal route.

Test with two users and a reviewer. Verify cross-account isolation, duplicate submissions, withdrawal and interrupted jobs. Define deletion deadlines for originals, derived files, logs and backups before the pilot. Limit operational logs to IDs and state changes. Pause writes or deliveries during incidents. Check queued work before resuming. Budget for moderation, storage, traffic and recovery drills.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What would you say if the board emptied tonight?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
