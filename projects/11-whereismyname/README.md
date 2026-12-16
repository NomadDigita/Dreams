# 11 • WhereIsMyName

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Name atlas

Turn a dial from absolute counts to prevalence. Watch region shading change and tap a variant to hear a permitted pronunciation.

### Implementation strategy

Compile a Unicode-normalised exact index while retaining source spellings. Use separate curated equivalence edges for variants. Build publishable aggregates before shipping data. Apply complementary suppression where totals expose hidden cells.

### Failure rehearsal

Compare composed and decomposed accents, then an unaccented spelling. Canonical equivalents match. The unaccented form stays distinct unless deliberately linked. Hidden cells never reach the client.

## Product specification

## Where else does your name appear?

Search for a given name or family name. Switch between total occurrences and frequency per million. Open a country to view data coverage.

## Core record

nameForm · kind · region · period · count · denominator · licence · variantGroup

## Rules for the first release

Use permitted aggregated registries. Preserve diacritics and distinguish births from residents. Offer variants by explicit opt-in. Suppress counts under 10 or any stricter source threshold.

## Acceptance scenarios

50 occurrences per 100,000 displays 500 per million. Missing data is grey. Searching a rare variant must not reveal a suppressed count by subtraction.

## Sharing and pilot measurement

Share a broad regional map. Measure searches with documented coverage. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add speaker-approved audio and cited linguistic notes.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Where else does your name appear?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
