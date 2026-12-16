# 17 • PassportLottery

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Route wheel

Draw an issuing country and animate accessible routes on a map. Select a route to reveal every assumption and the official evidence.

### Implementation strategy

Represent routes as directional records with validity intervals, purpose and passport type. Evaluate predicates before rendering. Conflicting matches yield unknown. Use the same evaluator for accessible search and map lines.

### Failure rehearsal

A→B can differ from B→A. Changing travel dates beyond the reviewed interval removes the classification. The official verification link remains available.

## Product specification

## How different could a journey be with another passport?

Spin for an issuing country, select a destination and compare short tourist visit categories under stated assumptions.

## Core record

issuer · destination · passportType · purpose · stayDays · category · source · checkedAt

## Rules for the first release

Curate a small set of official immigration pages. Separate advance authorisation, visa on arrival, advance visa and exemptions. Require travellers to check official rules. Hide stale or conflicting classifications.

## Acceptance scenarios

A rule for 30 days cannot cover a 60-day stay. An expired source yields a verification link only. Exclude domestic routes.

## Sharing and pilot measurement

Share an educational comparison with review date. Measure official-source visits. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add transit scenarios only after manual review.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “How different could a journey be with another passport?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
