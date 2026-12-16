# 04 • WorthTheTrip

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Two journeys

Race two day clocks from waking to returning home. Move an office-days slider to see the point where the offers trade places.

### Implementation strategy

Generate a discrete series for each feasible day count. Draw separate money and time plots and announce both winners. Solve the equality from marginal fares and verify neighbouring integer days. Avoid division when costs are equal.

### Failure rehearsal

A zero-fare remote role has a flat cost curve. A crossover outside the work month reads “No switch this month”. Never present a tie as a win.

## Product specification

## How much pay survives the commute?

Job seekers enter two offers, travel days, round-trip minutes, fares and work hours. Highlight the cash winner separately from the time winner.

## Core record

offerId · netMonthly · fare · minutes · days · workHours · currency

## Rules for the first release

Cash = pay − fare × days. Divide by work hours plus travel hours. A needs B cash plus A fares to break even. Compare one currency at a time.

## Acceptance scenarios

₦300k and ₦250k at ₦3,500 and ₦500 over 22 days leave ₦223k and ₦239k. Zero travel days zero out fares. Reject zero work hours.

## Sharing and pilot measurement

Copy differences without pay details. Measure revised offers. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add hybrid schedules and optional care costs.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “How much pay survives the commute?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
