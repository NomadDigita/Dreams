# 23 • VoiceWill

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Future listening room

Record a voice note, inspect the waveform and rehearse the recipient experience before sealing it for a chosen date.

### Implementation strategy

Bind encrypted media to a versioned schedule. Accept recipient consent before scheduling. Lock each job, recheck revocation, record an idempotency key and reconcile uncertain provider outcomes before retrying. Separate provider acceptance from playback.

### Failure rehearsal

Crash after provider acceptance but before local acknowledgement. A replay reconciles without resending. Revocation disables unopened playback links. The interface never promises recall of a delivered copy.

## Product specification

## Can a voice note arrive on a future birthday?

Record or import audio, choose a verified consenting recipient, pick a delivery time and preview the scheduled message. Allow cancellation and download.

## Core record

messageId · senderId · recipientId · audioKey · scheduledUTC · zone · status · attemptId

## Rules for the first release

Use a durable queue and an idempotent delivery provider. Recheck consent and cancellation before sending an expiring playback link. Describe delivery limits. Exclude legal wills and death-triggered messages.

## Acceptance scenarios

A retry cannot create two notifications. A revoked recipient receives none. Failed delivery alerts the sender. Test recovery after a queue outage.

## Sharing and pilot measurement

Provide a private scheduling receipt. Measure eligible deliveries acknowledged by the provider. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add a continuity plan before accepting multi-year commitments.

## Engineering and operations

Use a TypeScript client with a server API, Postgres and private object storage where files are needed. Scope signed-in writes to the owner. Anonymous participation needs a scoped session. Enforce checks on the server. Never expose privileged credentials in the browser. Separate public projections from private records. Delivery and matching details stay private.

Implement create, read, withdraw and report actions with opaque IDs. Validate payloads, limit submission rates and use idempotency keys on retries. Store timestamps in UTC. Apply unique constraints inside transactions. Public contributions require review before display. Expose only approved fields. Provide a moderation queue, reasons for rejection and an appeal route.

Test with two users and a reviewer. Verify cross-account isolation, duplicate submissions, withdrawal and interrupted jobs. Define deletion deadlines for originals, derived files, logs and backups before the pilot. Limit operational logs to IDs and state changes. Pause writes or deliveries during incidents. Check queued work before resuming. Budget for moderation, storage, traffic and recovery drills.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Can a voice note arrive on a future birthday?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
