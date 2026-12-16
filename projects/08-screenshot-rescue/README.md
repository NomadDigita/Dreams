# 08 • Screenshot Rescue

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Redaction workbench

Sweep a magnifier across a screenshot, accept or reject each finding and inspect the flattened output at pixel scale.

### Implementation strategy

Separate original bitmap, rectangle history and export buffer. Run OCR on overlapping tiles, deduplicate boxes in source coordinates and map pointer input through the inverse viewport transform. Only the final encoded output is shareable. Close bitmaps on reset.

### Failure rehearsal

Plant a fake email across tile boundaries and mask it after zoom. Undo, redo and export. Inspect decoded pixels and scan the output for recoverable metadata. Warn that missed content remains possible.

## Product specification

## What did you forget to blur?

A creator opens a screenshot, reviews highlighted text and QR regions, draws any missing masks and inspects a flattened copy before saving.

## Core record

pixels · orientation · regions[{x,y,w,h,type,selected}] · exportSize

## Rules for the first release

Bundle OCR and barcode recognition locally. Map boxes into oriented image pixels. Use opaque fills, render onto a new canvas and encode a fresh PNG. Explain missed detections before every export.

## Acceptance scenarios

Test rotated and scaled synthetic screenshots. Reopen output and verify covered pixels and absence of original metadata. When recognition fails preserve manual masking.

## Sharing and pilot measurement

Offer only the reviewed export. Measure time to a safe copy on seeded tests. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add batch processing with per-image approval.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What did you forget to blur?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
