# 02 • LifeReceipt

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Paper, motor and time accounting

Press Print to feel a motor catch, watch the paper advance, then pull the free edge sideways to tear. A second gesture folds the receipt beside a proposed routine. Keep tap controls for every gesture.

### Implementation strategy

Model a paper strip as constrained segments pinned to a slot. Feed length determines which printed lines exist. Advance at fixed steps with damping, gravity, bend limits and a capped accumulator. Render a premeasured local texture on a strip mesh. Synchronise motor ticks to distance travelled. Use the underlying receipt data for the export, never a frame grab.

### Failure rehearsal

Release halfway and see the paper settle. Tear twice quickly and get one result. Interrupt with a call and resume silently. The total, screen reader text and saved image agree after an edit.

## Product specification

## Where did the last five years go?

Anyone enters a time span and a typical day. A thermal printer issues a receipt. Change one habit and compare the next year.

## Core record

spanYears · categories[{label,minutes}] · selectedCategory · minutesSaved

## Rules for the first release

Multiply each daily fraction by the selected period. Give all unallocated time its own line.

## Acceptance scenarios

Eight hours daily across 12 years prints four years. Block 1,441 minutes and preserve the entries.

## Sharing and pilot measurement

Save a receipt with optional hidden categories. Measure successful exports in usability tests. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add separate routines for childhood, school and work.

## Build 01 • The first thirty seconds

Open on a cream paper roll against a deep green surface. The question above the printer reads “Where did your time go?” The first control is “Show me the last…” with 1, 5, 10 and custom years. Offer “Try an example” and “Enter my routine”. No date of birth, name or sign-in. Explain that the tool projects a typical day across a chosen period. An adult's current screen time must never be silently applied to infancy.

The editor starts empty in personal mode. Example mode fills sleep 480, work or study 360, scrolling 120, travel 60 and meals 90 minutes. Show the remaining 330 minutes as Other. Include weekends in the daily average. A helper converts 40 hours per week into roughly 343 minutes per day and shows the rounded value before accepting it.

Each row has a label, hours and minutes, plus removal. Allow up to twelve unique labels of 32 characters. Show a live 24-hour meter with numbers. Explain how to assign overlapping activities once, for example audio during a commute. On overflow, show “Your day is 45 minutes too long” beside the last edit and link to it. Never shorten another row automatically.

## Print sequence and export

On Print, capture an immutable snapshot. Feed the receipt down over about two seconds, reveal each line, then expose the tear edge and total. Give Skip immediate focus access. Printer audio is opt-in after a gesture. Cancel pending animation and sound on reset. With reduced motion show the finished receipt immediately. The accessible text table is the canonical output. All results remain readable without canvas or sound.

Use a monospaced face for amounts, a proportional face for instructions and a fallback with Yoruba diacritics. Show period, category, time, Other, total, “Paid with time” and a small assumptions note. No scolding language. Sort by minutes with stable input order for ties. Edit returns to populated inputs. Print again uses the revised snapshot.

Export through a local canvas at 1080 pixels wide with measured line wrapping and content-based height. Wait for fonts. A preview lets users hide labels by rolling their minutes into Other. Recompute totals after hiding. Strip private labels from filename, accessible share copy and image. Share the file only on explicit tap. Fall back to download, then selectable text. Never claim a successful post based on opening a share sheet.

## Domain model and numerical contract

Implement validateDay(input), allocate(input), projectChange(row, minutes), redact(snapshot, ids) and renderReceipt(snapshot). Keep these independent of browser state. Use integer years 1–120 and integer daily minutes 0–1440. Require at least one positive category. Reject malformed numeric strings, duplicate IDs, blank labels, fractions of a minute and out-of-range fields. A single 24-hour category is valid.

For display in hundredths of years, compute each exact share as spanYears × 100 × minutes / 1440. Floor each value. Distribute remaining hundredths in descending fractional remainder order with stable ties, including Other. Keep raw minutes for detail. A positive amount rounding to zero gets a “less than 0.01 year” detail. The summary must reconcile to the chosen period. Explain the rounding.

The next-year panel asks “What if you moved 30 minutes a day?” Limit choices to the selected activity. Annual hours freed = minutes × 365 / 60. Show this separately from elapsed time. A 30-minute change yields 182.5 hours or 7 days 14 hours 30 minutes. Let the user name where the time goes. Do not double count the transfer.

## Golden example

For five years in example mode, sleep prints 1.67, work 1.25, scrolling 0.42, travel 0.21, meals 0.31 and Other 1.14 years. Together they equal 5.00. A user hiding scrolling should see Other calculated from 450 minutes. With 480 minutes of sleep, 960 minutes remain when sleep is the only row.

## Implementation and launch

Build in four reviewable changes. First ship the pure functions and fixture tests. Next connect the editor and keyboard navigation. Then implement the receipt, motion and file generation. Finally test offline reopening if caching is enabled, review every export and record the launch demo using sample data. Proposed modules are domain/day.ts, domain/allocate.ts, ui/DayEditor.tsx, ui/Printer.tsx and export/png.ts. No server credentials or paid inference.

Test 1,000 generated valid days for exact allocation, then zero, overflow, empty, duplicate, very long and multilingual labels. Test rapid reprints, backgrounding mid-print, Android download denial, screen readers and a 320px viewport. Confirm no routine data leaves the device. Release if at least eight of ten pilot users can explain the estimate and save a receipt without guidance. If they read it as measured history, revise the question before launch.

Launch film. Open on the paper slowly printing “Scrolling”. Cut to the highlighted total and move 30 minutes to reading. End on “What would your receipt say?” Keep the demo under 20 seconds. No paid gate on the result. Optional later themes can fund maintenance.

## Engineering and operations

Build a static TypeScript app with a pure calculation or processing module, a form, a result component and a separate export module. Keep personal inputs in memory. No account, database, third-party tracking or remote processing. Bundle fonts and dependencies locally. Provide Reset and warn before discarding an unfinished edit.

Use a typed input object, a validation result keyed by field and an immutable output snapshot. A stale result must disappear when an input changes. For heavy work use a cancellable worker with a clear memory limit. A failed export leaves the result available for retry or manual copying.

Deploy a versioned static build to a preview and then production. Inspect network requests with fictional inputs. Fail release if any personal value leaves the device. Retain the last working build for rollback. Budget for static hosting and device testing. Avoid a recurring backend cost.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Where did the last five years go?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
