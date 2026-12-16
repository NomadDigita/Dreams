# 07 • Inflation Machine

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Living basket

Scrub years and watch identical packs leave the basket one by one. Tap a pack to inspect its price evidence and change left over.

### Implementation strategy

Process observations into comparable product series keyed by unit, grade, market and currency regime. Diff the old and new integer counts and animate only changed slots. Group large quantities in labelled stacks. Keep remainder in minor units.

### Failure rehearsal

Scrub 20 years in a second. The final visual count and cash balance must equal the last valid observation. Gaps stop the animation and explain why.

## Product specification

## What could this amount buy when you were a child?

Shoppers select a city, product and amount. A year slider fills a basket and shows the package size and dated price beside it.

## Core record

market · period · itemId · packageSize · unit · amount · currencyEra · source

## Rules for the first release

Normalise equivalent units. Whole packs = floor(budget / pack price). Keep actual prices separate from any later index estimates. Lock comparisons across currency reforms until conversion is verified.

## Acceptance scenarios

₦1,000 buys four ₦250 packs and two ₦400 packs. A missing year shows a gap. Different rice grades stay separate.

## Sharing and pilot measurement

Share two dated baskets with sources. Measure year comparisons. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add a user-defined family basket and a linked price history.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What could this amount buy when you were a child?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
