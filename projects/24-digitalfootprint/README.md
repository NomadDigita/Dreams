# 24 • DigitalFootprint

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Privacy mirror

Toggle between your own checklist and a visitor’s view. Remove a field from the simulation and see what still needs verification.

### Implementation strategy

Build a local graph of account categories and field types without identifiers. Record reported visibility, proposed action and independently rechecked state separately. Render unresolved items with a text legend.

### Failure rehearsal

Removing a simulated email never marks the platform fixed. Only a fresh manual check can close it. A session reset leaves no profile inventory in storage.

## Product specification

## What can strangers see on your public profiles?

Owners review their own public pages in a signed-out browser, check visible fields and build a private removal checklist.

## Core record

platform · fieldType · visibility · reviewedOn · action · resolved

## Rules for the first release

Use a guided manual self-audit. Store categories only in memory. Link to reviewed official account controls. Exclude bulk lookup, third-party profiles and collection of identifiers.

## Acceptance scenarios

Unchecked fields remain unknown. Marking a field hidden changes the checklist only. Reset clears all answers. A broken help link offers platform navigation.

## Sharing and pilot measurement

Download a private checklist without usernames. Measure completed follow-up reviews. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add local import of owner-provided account exports.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What can strangers see on your public profiles?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
