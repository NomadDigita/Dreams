# 18 • OnePhotoEarth

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Daily mosaic

Zoom from a globe of today’s photographs to a single credited image. Replay the day in capture or submission order with clear labels.

### Implementation strategy

Use moderated derivatives, region cells and an ordered publication stream. Increment a tile version after approval or withdrawal. Invalidate cached mosaics on removal. Default to submission time when capture time is unknown.

### Failure rehearsal

Two uploads racing for one author-day slot cannot publish twice. Withdraw a photo while another client is open and verify tile invalidation and the deletion audit.

## Product specification

## What did the world look like today?

Submit one original photo per UTC day, choose a broad region and add alt text. Explore approved photos in a globe or chronological feed.

## Core record

photoId · authorId · dayUTC · region · assetKey · alt · consent · state

## Rules for the first release

Enforce unique author and day. Strip metadata, re-encode images and publish at region level only. Reject identifiable bystanders without permission and sensitive locations.

## Acceptance scenarios

Concurrent uploads reserve one slot. A rejection allows replacement. Removing a photo removes all public derivatives and map references.

## Sharing and pilot measurement

Share a credited regional mosaic with permission. Measure represented regions per day. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add an opt-in yearbook with renewed permissions.

## Engineering and operations

Use a TypeScript client with a server API, Postgres and private object storage where files are needed. Scope signed-in writes to the owner. Anonymous participation needs a scoped session. Enforce checks on the server. Never expose privileged credentials in the browser. Separate public projections from private records. Delivery and matching details stay private.

Implement create, read, withdraw and report actions with opaque IDs. Validate payloads, limit submission rates and use idempotency keys on retries. Store timestamps in UTC. Apply unique constraints inside transactions. Public contributions require review before display. Expose only approved fields. Provide a moderation queue, reasons for rejection and an appeal route.

Test with two users and a reviewer. Verify cross-account isolation, duplicate submissions, withdrawal and interrupted jobs. Define deletion deadlines for originals, derived files, logs and backups before the pilot. Limit operational logs to IDs and state changes. Pause writes or deliveries during incidents. Check queued work before resuming. Budget for moderation, storage, traffic and recovery drills.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What did the world look like today?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
