# 10 • Subscription Funeral

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Renewal waterfall

Slide forward through a calendar while subscriptions land as coins on their due dates. Mute a service and see which future charges disappear.

### Implementation strategy

Use date-only recurrence rules anchored to the original billing day. Merge sorted events into per-currency ledgers with prefix totals. Recompute affected streams after edits. Mark hypothetical cancellations distinctly.

### Failure rehearsal

A Feb 29 annual renewal follows the disclosed month-end rule and returns to Feb 29 in a leap year. Charges at the exclusive end remain outside totals.

## Product specification

## What do your recurring payments add up to?

Households add subscriptions, choose a horizon and tap services to cancel hypothetically. A running counter shows the change.

## Core record

name · amount · intervalMonths · nextDue · endDate · horizon · currency

## Rules for the first release

Enumerate due dates in the half-open interval from today to the horizon. Clamp billing to month end while retaining the original day. Hold prices constant and separate currencies.

## Acceptance scenarios

Twelve monthly payments of ₦2,000 total ₦24,000. A cancelled renewal adds zero. January 31 returns to March 31 after February.

## Sharing and pilot measurement

Export an optional private checklist. Measure plans with a selected cut. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add calendar reminders linked to verified provider help pages.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What do your recurring payments add up to?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
