# 20 • TimeExchange

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Skill matching room

Overlay two weekly calendars and snap two exchange sessions into common free space. Show why each proposed partner fits.

### Implementation strategy

Represent availability as local recurring rules expanded into UTC intervals. Intersect both calendars and guard both people’s reservations in a transaction. Expire holds server-side. Publish a confirmed event through a transactional outbox.

### Failure rehearsal

Race two acceptances on one slot. Only one booking succeeds. A blocked relationship cancels outstanding holds. Replayed confirmations cannot duplicate calendar notices.

## Product specification

## Can one hour of your skill buy one hour of someone else’s?

Adults list a teachable skill, desired skill and availability. Review reciprocal matches and agree to two remote sessions.

## Core record

memberId · offers · wants · timeZone · slotsUTC · pairId · sessionState

## Rules for the first release

Match reciprocal tags and intersect intervals. Require two distinct 60-minute sessions and mutual acceptance. Lock bookings transactionally. Keep chat internal and avoid public contact details.

## Acceptance scenarios

Two people cannot reserve the same slot. A block ends contact. A disputed session stays unresolved until review. Test daylight-saving transitions.

## Sharing and pilot measurement

Share a public skill request only. Measure pairs completing both sessions. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add group classes after moderation capacity is proven.

## Engineering and operations

Use a TypeScript client with a server API, Postgres and private object storage where files are needed. Scope signed-in writes to the owner. Anonymous participation needs a scoped session. Enforce checks on the server. Never expose privileged credentials in the browser. Separate public projections from private records. Delivery and matching details stay private.

Implement create, read, withdraw and report actions with opaque IDs. Validate payloads, limit submission rates and use idempotency keys on retries. Store timestamps in UTC. Apply unique constraints inside transactions. Public contributions require review before display. Expose only approved fields. Provide a moderation queue, reasons for rejection and an appeal route.

Test with two users and a reviewer. Verify cross-account isolation, duplicate submissions, withdrawal and interrupted jobs. Define deletion deadlines for originals, derived files, logs and backups before the pilot. Limit operational logs to IDs and state changes. Pause writes or deliveries during incidents. Check queued work before resuming. Budget for moderation, storage, traffic and recovery drills.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Can one hour of your skill buy one hour of someone else’s?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
