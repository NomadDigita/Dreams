# 09 • BornElsewhere

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Birth draw

Spin a physical-looking globe, then peel back a yearbook for the selected economy. A second panel explains the odds.

### Implementation strategy

Compute the draw before animation from a validated probability table. Map a uniform sample through cumulative weights. Ease the camera to the chosen centroid. Save the seed and table version only for an optional replay.

### Failure rehearsal

Changing animation speed or skipping motion cannot change the draw. Synthetic weights 1 and 3 put sample 0.249 in the first bucket and 0.25 in the second.

## Product specification

## What conditions surrounded your birth year elsewhere?

Select a year and spin a globe. Compare two country profiles across school access, life expectancy at birth and income, each with a definition.

## Core record

country · year · indicator · unit · value · population · source

## Rules for the first release

Offer equal-country draws or draws weighted by recorded births for the year. For the latter require birth counts, never substitute total population. Show coverage and avoid individual predictions.

## Acceptance scenarios

For 10 and 30 births the cumulative split is 25/75. A missing indicator stays blank. Boundary changes require a historical label.

## Sharing and pilot measurement

Share an illustrated pair of country profiles. Measure evidence panels opened. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add verified local historical events.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What conditions surrounded your birth year elsewhere?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
