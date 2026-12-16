# 25 • EarthBirthday

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Date press

Turn the date wheels and see an edition assemble from dated stories, maps and permitted images. Tap any headline for provenance.

### Implementation strategy

Prepare event shards by year and day. Deduplicate syndications with canonical event IDs. Rank exact matches before related items. Use measured column layout with overflow pages. Render user-selected dates locally.

### Failure rehearsal

A UTC conversion must not move a local birthday by one day. February 29 in a non-leap year is rejected. A correction updates every edition using that event ID.

## Product specification

## What happened on the day you were born?

Enter a date and open a newspaper-style page of verified events, space imagery and regional stories. Filter by theme.

## Core record

eventId · date · precision · zone · topic · title · source · rights

## Rules for the first release

Match the exact recorded date first. Put anniversaries and nearby images in separately labelled sections. Keep dates local when selecting from prebuilt year files.

## Acceptance scenarios

February 29 returns only valid matches. A month-only record cannot appear as an exact event. Missing imagery leaves a text edition.

## Sharing and pilot measurement

Export a front page with the birth year optionally hidden. Measure source opens. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add language editions and local newspaper partnerships.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What happened on the day you were born?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
