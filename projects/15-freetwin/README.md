# 15 • FreeTwin

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Feature switchboard

Drop a screenshot into a local matcher, confirm the app and lock the three features you refuse to lose. See alternatives rearrange as locks change.

### Implementation strategy

Map locally recognised words to curated aliases. Use a capability bitset for hard filters and a separate preference score. Keep unknown support distinct from confirmed support. Explain exclusions with the first failing constraint.

### Failure rehearsal

If every candidate fails, expose the smallest constraint relaxation for inspection. Do not silently relax the filter or send the screenshot for identification.

## Product specification

## Which free tool can do this exact job?

Choose an app or identify it from a locally processed screenshot. Confirm the match and mark essential features, platform and export format.

## Core record

appId · platform · capabilities · limits · licence · reviewDate · source

## Rules for the first release

Filter by hard requirements first. Rank remaining entries by optional features matched. Separate open source, free tiers and trials. Discard input pixels after identification.

## Acceptance scenarios

A trial fails the permanently free filter. An uncertain screenshot opens text search. A missing required export format excludes the candidate.

## Sharing and pilot measurement

Share a comparison table. Measure successful matches with all essentials. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add tested migration recipes and example exports.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Which free tool can do this exact job?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
