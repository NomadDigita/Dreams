# 27 • OneDollarEarth

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Dollar market

Rotate a globe of photographed purchases. Line up the same item in three cities and switch between what was actually bought and equivalent quantities.

### Implementation strategy

Store original minor units and a dated rate snapshot with source and precision. Use exact comparisons before rendering. Separate verified whole purchases from hypothetical unit fractions. Cluster by city and moderate duplicates with a perceptual hash plus human review.

### Failure rehearsal

A missing weekend rate stays pending under the strict-date rule. Two different photos of one receipt count once. A corrected rate rebuilds eligibility and invalidates affected cards.

## Product specification

## What can one US dollar buy on your street?

Contributors photograph an ordinary purchase, enter city, quantity, local price and purchase date. Visitors explore verified purchases on a globe.

## Core record

purchaseId · city · item · quantity · unit · localMinor · currency · date · fxSource · rate · photoKey · status

## Rules for the first release

Use a documented purchase-date rate in local units per USD. Divide the price by that rate before rounding. Separate actual purchases under $1 from calculated portions. Strip metadata and redact receipts.

## Acceptance scenarios

At 1,000 units per USD, 999 qualifies and 1,001 fails even if both display $1.00. A missing rate queues review. Duplicate photos count once.

## Sharing and pilot measurement

Share credited city cards with dates and units. Measure cities with three independent verified items. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add a weekly same-item challenge across countries.

## Engineering and operations

Use a TypeScript client with a server API, Postgres and private object storage where files are needed. Scope signed-in writes to the owner. Anonymous participation needs a scoped session. Enforce checks on the server. Never expose privileged credentials in the browser. Separate public projections from private records. Delivery and matching details stay private.

Implement create, read, withdraw and report actions with opaque IDs. Validate payloads, limit submission rates and use idempotency keys on retries. Store timestamps in UTC. Apply unique constraints inside transactions. Public contributions require review before display. Expose only approved fields. Provide a moderation queue, reasons for rejection and an appeal route.

Test with two users and a reviewer. Verify cross-account isolation, duplicate submissions, withdrawal and interrupted jobs. Define deletion deadlines for originals, derived files, logs and backups before the pilot. Limit operational logs to IDs and state changes. Pause writes or deliveries during incidents. Check queued work before resuming. Budget for moderation, storage, traffic and recovery drills.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What can one US dollar buy on your street?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
