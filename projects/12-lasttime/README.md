# 12 • LastTime

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Visit constellation

Move a visits-per-year slider and see the next few years fill with small lights. Pick a light to suggest an actual date.

### Implementation strategy

Use a keyed scene by year and visit index. Distinguish approximate frequency markers from scheduled events. Convert only a confirmed date to a local calendar file. Escape calendar fields and use opaque event IDs.

### Failure rehearsal

Changing the forecast preserves confirmed plans. A nickname with commas or newlines cannot create extra events. No automatic call or invitation is sent.

## Product specification

## How many visits fit into the years you choose?

Choose a person by a private nickname, a hypothetical period and a visit rhythm. Tap a circle to plan the next visit.

## Core record

alias · years · visitsPerYear · chosenDate

## Rules for the first release

Multiply the horizon by the annual rate. Render whole visits and explain fractions in text. Use a planning horizon without predicting lifespan. Keep the tone gentle.

## Acceptance scenarios

Two visits annually for 25 years gives 50 circles. Zero visits offers an optional first plan. Opening a calendar requires a separate tap.

## Sharing and pilot measurement

Keep results private. Measure whether a test participant can create a reminder. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add a comparison of two possible visit schedules.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “How many visits fit into the years you choose?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
