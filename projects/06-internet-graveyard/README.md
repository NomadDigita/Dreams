# 06 • Internet Graveyard

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Archive walk

Walk a miniature timeline of services. Hover or focus a marker to reconstruct its final interface, then follow where its users went.

### Implementation strategy

Keep a dated event graph with successor links. Lay out markers by closure year with deterministic collision offsets. Use sanitised, rights-cleared captures rather than executable archive embeds. Traverse cycles with visited IDs.

### Failure rehearsal

A merger of two services into one opens the same destination from both. A cycle cannot freeze navigation. Retracted evidence removes the marker on rebuild.

## Product specification

## Where did your favourite websites go?

Visitors wander a cemetery by year or search a directory. Open a headstone for a service timeline, archived link and successor projects.

## Core record

serviceId · launch · closure · status · evidence · screenshotRights · successor

## Rules for the first release

Distinguish shutdown, acquisition, rebrand and partial closure. Require a dated announcement or reviewed archival evidence before listing a death.

## Acceptance scenarios

A rebrand stays outside the cemetery. An unavailable archive leaves the timeline readable. An unknown day displays only the year.

## Sharing and pilot measurement

Share a memorial permalink. Measure archive visits. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add moderated memories and one flower per visitor per day.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Where did your favourite websites go?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
