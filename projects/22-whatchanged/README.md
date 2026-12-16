# 22 • WhatChanged

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Difference microscope

Drag a synchronized lens over two files, blink between versions or step through changes by keyboard. Toggle noise filtering with the hidden count visible.

### Implementation strategy

Tokenise text into lines then grapheme-aware word spans. For images use bounded tiles, connected regions and a user-adjustable threshold. Preserve unmatched margins. Cancel older worker jobs when a file changes.

### Failure rehearsal

A one-pixel mark at a tile corner survives strict comparison. A moved paragraph remains visible in the summary. A late worker result cannot overwrite a new file pair.

## Product specification

## What changed between these two versions?

Open two documents or screenshots side by side. Jump between changes, filter whitespace and save a summary.

## Core record

leftFile · rightFile · mode · page · threshold · regions

## Rules for the first release

Start with plain text, PNG and JPEG. Use line then word differences for text and pixel differences on aligned images. Show original dimensions and preserve unmatched edges.

## Acceptance scenarios

Identical files return zero. A one-character edit is highlighted. A larger image reveals its extra strip. Unsupported PDF files receive an explicit message.

## Sharing and pilot measurement

Export a reviewed difference report. Measure seeded changes found. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add local PDF rendering with separate text and scan modes.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “What changed between these two versions?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
