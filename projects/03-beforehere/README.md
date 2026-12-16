# 03 • BeforeHere

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Time window

Drag a lens over a present-day street to uncover an archived scene. Snap to dated landmarks to explain what changed.

### Implementation strategy

Build pyramids of licensed image tiles. Store control-point pairs and a transform per alignment. Reject unstable fits using held-out landmarks. Stream only visible tiles with one level of prefetch. Keep the native crop accessible.

### Failure rehearsal

Compare two scans with perspective differences. If the held-out error exceeds the reviewed tolerance, replace the overlay with synchronised side-by-side views.

## Product specification

## What stood here before this street existed?

Residents search a place, select two dated photographs and drag a divider. A list view describes both scenes and links to the archive.

## Core record

placeId · bounds · captureDateRange · imageId · rights · alignmentError · credit

## Rules for the first release

Use a curated district first. Register images against shared landmarks. If alignment fails editorial inspection, switch to paired photos with separate captions.

## Acceptance scenarios

A neighbourhood with one image offers a dated postcard. A photo dated 1960–69 must never appear as exactly 1960.

## Sharing and pilot measurement

Export only licensed comparisons with attribution. Measure pairs opened. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Invite local archives to contribute scans with documented reuse terms.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What stood here before this street existed?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
