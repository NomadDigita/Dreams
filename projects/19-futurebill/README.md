# 19 • FutureBill

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Ownership simulator

Scrub a product’s lifetime and see the moment a cheaper purchase becomes the costlier one. Tap any jump for its underlying bill.

### Implementation strategy

Generate cash events with stable IDs. Prefix-sum gross cost and model resale only at the selected endpoint. Detect all sign changes between alternatives, including temporary ties. Never interpolate past an unknown repair.

### Failure rehearsal

A once-only battery replacement changes the curve exactly once. A short horizon excludes it. Removing the repair restores the original trajectory without rounding drift.

## Product specification

## What will this purchase cost to own?

Compare two items over a common horizon. Enter upfront price, usage, maintenance, repairs and expected resale. Inspect cumulative costs by month.

## Core record

purchase · months · uses · costPerUse · maintenanceEvents · resale · currency

## Rules for the first release

Total = purchase + usage costs + scheduled expenses − final resale. Apply resale once. Show assumptions and allow a zero-resale scenario.

## Acceptance scenarios

100 purchase plus 20 upkeep less 30 resale yields 90. Zero uses hides per-use cost. A repair beyond the horizon is excluded.

## Sharing and pilot measurement

Share a cost curve with optional hidden values. Measure scenario changes. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add energy use and sensitivity ranges.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What will this purchase cost to own?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
