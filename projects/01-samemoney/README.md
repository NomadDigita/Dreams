# 01 • SameMoney

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Globe and comparison engine

Drag the globe, tap an economy and pin it. Keep the home anchor fixed while dragging the salary dial. Converted amounts move, relative colour stays stable. A time scrubber switches complete yearly snapshots.

### Implementation strategy

Load simplified boundaries once, index features by economy ID and render selected outlines above a choropleth. Use pointer ray intersection with the sphere, then geographic containment with an antimeridian test. Tiny states get searchable markers. Maintain one selection store for globe and list. Abort obsolete year requests and discard late responses by generation ID.

### Failure rehearsal

Switch years A→B→A under artificial latency, lose the WebGL context and select an island in the list. The year, legend, cards and attribution must match one release throughout.

## Product specification

## How far would the same pay go abroad?

Remote workers choose a home economy, reference year and monthly take-home amount. Pin two destinations on a flat map and compare purchasing power in a ranked list.

## Core record

economy · currency · year · householdPPP · fxPerUSD · release

## Rules for the first release

Convert via the annual USD cross rate. Divide each converted amount by the local consumption PPP factor and compare with home.

## Acceptance scenarios

If the two price levels match, show 1.00×. A missing factor must remove the estimate without removing its country.

## Sharing and pilot measurement

Export the ratio and year with salary hidden. Measure completed comparisons. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add dated market baskets once individual prices can be documented.

## Build 02 • Define the comparison

A remote worker asks “If I kept the same monthly pay, how far would it go elsewhere?” Start with a single historical reference year and national average consumption prices. The user enters monthly take-home money in the source economy’s local currency for that year. Show the year beside the input. For a current salary applied to old data, explicitly call it a hypothetical in that year's prices. Do not describe historical exchange rates as live quotes.

The result answers two different questions. First, what spending power would the converted money represent? Second, what local amount would roughly match home purchasing power? Avoid individual wealth ranks, migration advice or claims about rent, tax liability and living standards. Keep all amounts monthly.

## Experience

Open with Nigeria preselected as an editable example, empty amount and a “Try sample” action. Show supported years and economies before requesting input. Candidate pilot economies are Nigeria, Ghana, Kenya, South Africa, India, the UK, Canada and the US. Publish only economies passing the coverage review. Include an accessible searchable list even when map rendering fails.

After Calculate, anchor home at 1.00×. Show a destination card with converted amount, purchasing-power ratio, equivalent-pay target, reference year and “How we calculated this”. Pin up to three cards. Give the map a neutral midpoint, text values and a separate missing-data pattern. Fit small screens with stacked cards. Rank by unrounded ratios. Explain why switching the salary changes amounts while ratios remain constant.

Share a preview showing country pair, ratio, reference year and methodology link. Exclude entered and derived amounts by default because either can reveal salary. Shared URLs allow only validated home, destination and year. Never place income in query strings, analytics or server errors.

## Reference data and evidence

Household and NPISH final consumption PPP factor, local currency per international dollar, World Bank indicator PA.NUS.PRVT.PP. https://data.worldbank.org/indicator/PA.NUS.PRVT.PP

Official exchange rate, period average in local currency per US dollar, World Bank indicator PA.NUS.FCRF. https://data.worldbank.org/indicator/PA.NUS.FCRF

Use these as candidate historical sources. Retain source attribution, retrieval date, observation year, revision and reuse terms. Verify the underlying provider terms for each release. Do not substitute GDP PPP, market spot rates or a neighbouring economy’s data. Where multiple exchange markets make the official rate misleading, flag the limitation prominently or withhold the comparison.

## Calculation contract

Let A be income at home, F the annual local units per US dollar, P the household PPP factor, h home and d destination. For positive values, converted cash C = A × Fd / Fh. Home volume H = A / Ph. Destination volume D = C / Pd. Relative purchasing power R = D / H. Equivalent local pay E = A × Pd / Ph. Cross-check C / E = R. The percentage change is (R − 1) × 100. A reading of 1.25× means roughly 25% more consumption volume under this model.

Synthetic fixture only. A = 120,000, Fh = 600, Ph = 300, Fd = 60 and Pd = 24. Converted cash is 12,000. Home volume is 400 and destination volume is 500. R is 1.25 and E is 9,600. Reversing the route yields 0.80×. Home against itself returns the original amount and 1.00×. No fixture may enter the public dataset.

Use decimal arithmetic with unrounded source values. Round currency at presentation according to the currency’s minor units. Reject zero, negative, infinite, ambiguous or malformed income. Reject mixed periods and nonpositive denominators. For close ratios that display as 1.00× show “about the same”. Avoid false precision.

## Data pipeline and interfaces

A scheduled import or manual release job fetches both series by indicator and year, paginates to completion and archives raw responses privately. Join on economy code and year. Exclude aggregates. Join a reviewed historical currency table with validity dates. Reject duplicate keys, ambiguous currency changes and mismatched units. Write coverage reasons separately. Resolve a shared year across the selected economies. Offer another year explicitly when necessary.

Serve static GET /data/manifest.json containing release, years, supported codes, source URLs, retrieval time and bundle checksums. GET /data/{release}/{year}.json returns rows with iso3, currency, year, fxPerUsd, householdPpp and flags. Use decimal strings. The client calls compare(amount, homeRow, destinationRow) locally. No income endpoint. Validate each downloaded bundle against its manifest. Cache by immutable release ID.

Review monthly for revisions. Require review for a missing pilot economy, unexpected currency change or a ratio shift above 15% from the previous release. These thresholds are editorial alerts. Publish by changing the manifest only after validation. Retain the prior bundle and revert the manifest if the release fails. Display the last verified year on failure. If no usable bundle exists, disable calculation and show retry.

## Verification and growth

Build the fixture calculator first, then the importer and coverage report, the list and cards, and finally the optional map and share preview. Test identity, reciprocity, transitivity, amount scaling, rounding, offline errors, unsupported territories and right-to-left formatting. Independently recalculate at least five real pairs before public launch. Ten pilot users should be asked to distinguish converted cash from equivalent pay. Require eight correct explanations and no leaked income in captured requests.

For phase two, collect city, item specification, unit, price, currency, observation date, source rights and sample count. Only show whole units when local observations and conversion periods align. Display apartment listings and meal examples separately from national averages. Keep unavailable cities visible as gaps.

Launch film. Enter a sample income, pin two verified destinations, then reveal the equivalent monthly pay in each. End on the source year. Use observed values only after the import passes review. Keep basic comparison free. Consider licensed research exports only after redistribution rights are confirmed.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “How far would the same pay go abroad?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
