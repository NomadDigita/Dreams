# From specification to a working experience

[Directory](../README.md) · [Quality gates](engineering.md)

These are proposed implementation PRs. Deliver a working preview with each step. Use synthetic inputs in public demos until all data checks pass.

## 01 · [LifeReceipt](../projects/02-lifereceipt/README.md)

**LR1 — Truth before motion.** Create a typed day model and editor with an accessible receipt. Bundle a labelled example. Implement allocation as integer numerators with stable remainder ordering. Property-test conservation of 1,440 daily minutes and 100 × years display units. Include zero residual, one-minute inputs, duplicate labels, 1,441 minutes and hiding every row. Deliver a usable receipt with graphics disabled.

**LR2 — Paper prototype.** Build a standalone scene with a fixed motor slot, strip mesh and one local typographic texture. Begin with 32 rows, a 1/120 second step and at most six catch-up steps per frame. Pin the top edge. Integrate gravity and drag, solve neighbour distances and soft bend limits, and keep the strip outside the housing. Interpolate displayed positions. Profile before increasing subdivisions. Use a shadow under the slot to show depth. Never stretch printed numerals to fake feeding.

**LR3 — Controller and sensory feedback.** Use editing → feeding → ready → pulling → detached. A cancelled pull returns to ready. Test a starting tear threshold of 35% paper width with hysteresis and tune it in user trials. Give Tear a keyboard equivalent. Skip jumps to ready, with a full result available. One print revision owns one audio graph. Drive a filtered noise burst and short motor pulses from advancing distance. Cancel on visibility loss and require explicit resume for sound. Reset disposes scene resources and returns focus to the first field.

**LR4 — Personal result.** Implement redaction before layout and export. Test an input with a unique fake label, hide it and inspect the file, share text and network log. The export contains the estimate period and assumptions. Verify the next-year transfer preserves total minutes. Compare print and export using the same snapshot ID. Device review includes a long label, invalid time, no sound, a refused share and repeated prints.

**Pilot question** — Can the person explain why the estimate changes when they change their routine? If they think the phone observed their past, revise the opening copy. Do not ship a surveillance impression.

## 02 · [SameMoney](../projects/01-samemoney/README.md)

**SM1 — Headless comparison.** Implement the pure decimal model and unit tests in the project brief. Keep every row tagged with currency, observation year and release. Explicitly reject mixing years or releases. Compare A→B→C against A→C before rounding. Render a keyboard-accessible list using a visibly synthetic fixture.

**SM2 — Reviewed edition.** Import the two documented indicators, archive provenance, validate currency history, generate a coverage report and compare revisions. Produce a review table of accepted, excluded and quarantined economies with reasons. Hash bundles, stage them, verify a fresh download, then promote the manifest. Rehearse reverting to the prior release. Without reviewed coverage, keep the fixture private to development.

**SM3 — World scene.** Choose geometry with documented redistribution rights and maintain a mapping from shapes to statistical codes. Expose disputed or unsupported coverage without inventing values. Keep country identity stable across mesh detail levels. Rotate using quaternions and damp velocity after release. Stop on user input. With reduced motion, change selection instantly. Use a diverging scale centred on log ratio zero with explicit ticks 0.5×, 1× and 2×. Hatch missing values and give extremes numeric labels. No green/red-only distinction.

**SM4 — Synchronisation.** One selected edition drives cards, tooltip, map, data table and export. Stage new bundles before atomically replacing the old snapshot. Simulate slow networks, missing shapes, currency reforms and two economies sharing a currency. Verify the data table remains usable on graphics failure. A share preview contains the year, source and ratio without a recoverable personal amount.

**Pilot question** — Ask users to identify which amount they could exchange and which amount represents the modelled equivalent. If they conflate the two, revise both labels before adding countries. Start city baskets only after obtaining separate dated price evidence.

## Before project three

Review both releases for device cost, calculation errors, confusion and repeat use. Rank remaining ideas by observed user need, quality of available evidence, ability to demonstrate a complete interaction and ongoing operational load. A community app needs an accountable moderator and a recovery plan before invitations.
