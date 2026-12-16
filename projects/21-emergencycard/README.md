# 21 • EmergencyCard

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Pocket card press

Flip between the front and reverse of a life-size card, then preview a print sheet with trim marks. Check readability at large text sizes.

### Implementation strategy

Use one physical page model for preview and print. Measure actual glyphs after fonts load. Reflow overflow onto another page with repeated identification. Provide a calibration line and explicit 100% print instructions.

### Failure rehearsal

Measure a 50 mm reference line on paper. Check a long bilingual contact and a right-to-left label. No clipped numbers, silent truncation or sensitive data in filenames.

## Product specification

## Can someone find your chosen emergency contact offline?

Fill in contact details and optional user-written notes. Preview what a stranger could see, then print a wallet card and a larger accessible copy.

## Core record

displayName · contacts · language · notes · updatedDate

## Rules for the first release

Render entered text verbatim with high contrast. Require review of all details. Provide no automated medical instructions. Keep sensitive fields optional and omit public links.

## Acceptance scenarios

Long names wrap. Overflow creates another page or requests shortening. Verify a real print at 100% scale and confirm offline access.

## Sharing and pilot measurement

Export locally with no automatic sharing. Measure first-attempt legibility. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add independently reviewed translated field labels.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Can someone find your chosen emergency contact offline?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
