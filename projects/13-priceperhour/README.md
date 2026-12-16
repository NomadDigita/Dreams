# 13 • PricePerHour

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Work clock

Turn a price dial and watch a workday clock fill, then stack full shifts beside the remaining hours.

### Implementation strategy

Use rational arithmetic until final rounding. Split minutes by shift length and group long timelines into weeks of specified shifts. Keep spoken totals separate from decorative motion.

### Failure rehearsal

A price equal to a shift ends on a complete ring. Increasing it by one minor unit adds one minute after ceiling. Empty pay never produces infinity.

## Product specification

## How many hours of work does this cost?

A shopper enters net pay, paid hours for the same period and a purchase total. A clock fills with the work time required.

## Core record

net · hours · price · currency · shiftHours

## Rules for the first release

Required minutes = ceiling(price × hours × 60 / net). Convert to shifts using the chosen shift length. Reject zero pay and negative costs.

## Acceptance scenarios

₦160,000 for 160 hours makes ₦2,500 equal 2h 30m. A free item gives zero. Editing pay recalculates the clock.

## Sharing and pilot measurement

Share hours only. Measure second-item comparisons. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add optional work expenses and recurring purchases.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “How many hours of work does this cost?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
