# 14 • RentRadar

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Rent floor plan

Slide a rent budget across cities and compare floor areas as rooms drawn at the same scale. Toggle the cash needed on move-in day.

### Implementation strategy

Index offers by canonical listing and city. Separate recurring, upfront and refundable amounts. Use square roots for room-side scaling and label inferred shapes as area diagrams. Where space is unknown show a listing without a diagram.

### Failure rehearsal

A 100 m² room has twice the illustrated side length of 25 m². A duplicate listing with a new tracking URL counts once. Never infer a floor plan from price.

## Product specification

## What could your rent get you in another city?

Renters set total monthly housing budget, bedroom count and currency. Compare dated listing samples with fees and floor area visible.

## Core record

listingId · city · rent · billingPeriod · fees · deposit · area · rooms · observedAt · fxDate

## Rules for the first release

Convert annual rent to monthly equivalents and show actual upfront cash separately. Deduplicate listings and exclude expired offers. Show asking prices and sample size.

## Acceptance scenarios

₦1.2m yearly is ₦100k monthly before fees. A refundable deposit affects upfront cash only. No matches should offer filter changes.

## Sharing and pilot measurement

Share a dated city comparison without addresses. Measure comparable matches. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add commute budgets and neighbourhood summaries where licensed.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What could your rent get you in another city?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
