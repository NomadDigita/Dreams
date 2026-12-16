# Engineering field guide

[Dreams](../README.md) · Proposed decisions for the first implementations

## What we are building

The computational model owns the facts. The interactive scene makes them tangible. A semantic interface gives the same controls and results to keyboard, touch and assistive technology users. Shipping immutable files from a CDN is compatible with real-time simulation, local image processing and interactive 3D. A hosted service earns its place when people share state, require durable delivery or depend on reviewed data releases.

## Proposed boundaries

Use strict TypeScript. Start with Vite and React for the shell, native DOM for forms, Canvas 2D for measured drawing and Three.js where depth and camera movement convey meaning. Load expensive engines on demand. Use Web Audio only after intent. For later hosted services consider Postgres with Supabase and server-side workers. Vercel is a candidate for independent web deployments. No infrastructure is configured here.

| Layer | Owns | Cannot own |
|---|---|---|
| Domain | Immutable inputs, units, validation, deterministic outputs | Frames, device APIs, network |
| Controller | Commands, cancellation, state transitions, revision checks | A second implementation of the maths |
| Scene | Geometry, materials, motion, camera, sound cues | Authoritative results or permissions |
| Accessible view | Forms, text, focus, error recovery | Hidden personal analytics |
| Adapters | Versioned sources, file encoding, delivery, persistence | Silent changes to assumptions |

Start each project independently. Suggested future paths are apps/<slug>/src/{domain,controller,scene,ui,adapters} and tests/{fixtures,integration,e2e}. Keep specifications in projects/. Extract a shared module only after two real consumers agree on units, lifetime and failure modes. Pin runtime and package manager versions and commit the lockfile with the first implementation. Document clean install, build, test and preview commands in that PR.

## Interaction protocol

1. Validate an intent. Store a monotonically increasing revision and one immutable model. Preserve editable fields when rejecting input.
2. Compute synchronously for small calculations. Pass larger jobs to a worker with request ID and revision. A response must match both. Cancel unused work and release owned buffers.
3. Render a usable text result first. Enhance the same snapshot. Apply motion changes on animation frames, never on every pointer event. Separate CSS pixels from drawing-buffer coordinates.
4. Capture a pointer only on a manipulation handle. Release on cancel, lost capture or interruption. Preserve page scrolling outside the handle. Offer buttons for all gestures. Conserve focus across transitions.
5. Export from the reviewed snapshot. A later edit invalidates the preview. Distinguish cancelled, saved, handed to OS and failed. A user can always retry without retyping.

## Performance budgets to test

Start with a 200 KiB compressed JS budget for the initial usable shell. Report optional scene and model bytes separately. Test a cold visit on a physical budget Android phone and an integrated-graphics laptop. Record model, browser, viewport, network preset, device pixel ratio and five traces. Aim for usable controls within 3 seconds on 4 Mbps with 150 ms latency. Report misses with evidence.

During a 15-second drag aim for p95 frame duration under 20 ms on the reference desktop and 34 ms on the phone. Cap pixel ratio, reduce shadows and simplify geometry in that order. Preserve numerical precision. Stop idle render loops. Run 20 open/reset cycles and inspect retained canvases, workers, audio nodes and textures. Lose and restore graphics context. An accessible working result must survive.

## Visual and sound review

Storyboard the idle invitation, first touch, resistance, release, result and recovery. Identify the one physical property carrying meaning. For paper it is length. For a globe it is location. Review a slow-motion capture against the input trace. Trigger sound from model events, ramp gain on cancellation and keep mute visible. No essential information lives in motion, colour or audio alone.

Test at 320, 390, 768 and 1440 CSS pixels, 200% zoom, large system text, keyboard only, TalkBack and reduced motion. Check long Yoruba labels, mixed-direction strings and decimal separators. Prefer 44px hit areas. Keep focus visible. Use polite live summaries on committed changes rather than continuous frame announcements.

## Trust boundaries

Treat uploaded files, dataset strings and remote messages as untrusted. Validate size, decoded dimensions, format and schema before expensive work. Render text literally. Keep original private content out of URLs, crash reports, logs, previews and build fixtures. Test with synthetic canaries and inspect requests and storage after reset. Prevent third-party scripts from reading personal tools.

On hosted projects, deny by default and test owner, stranger, anonymous and moderator access independently. Enforce ownership in storage and database policies. Use server-only credentials, scoped uploads, expiry and per-action quotas. Use a private staging environment with generated data. Before accepting real submissions document consent, deletion across backups, abuse escalation, operator hours and spending limits. No secrets in Git, including test tokens.

## Delivery gates

- **Model** — reproducible examples and invariants, invalid inputs and a product-specific failure case. Require independent calculation for sourced comparisons.
- **Vertical slice** — one useful end-to-end outcome on a phone. Test offline or interrupted service, stale work, back navigation and cancellation.
- **Craft** — record the key interaction, accessible alternative, device traces, visual regressions and export fidelity. Use seeded data and fixed clocks for snapshots.
- **Preview** — run clean installation, type checks, unit and integration tests, production build and browser journeys in CI. Pin action versions when CI is introduced. Include an independent review of rights and privacy where relevant.
- **Release** — name the owner, revision, data edition, rollback target, alert thresholds, cost ceiling and remaining limitations. Separate preview and production credentials. Rehearse rollback before inviting users.

A wrong calculation, privacy disclosure, inaccessible core path or duplicate delivery blocks release. Record smaller exceptions with an owner and expiry. During an incident stop affected writes or outputs, preserve minimal diagnostic evidence, revert the affected build or manifest, verify a known case and record a regression test. For irreversible actions reconcile provider state before replaying work.

## Evidence of usefulness

Ask someone unfamiliar with the project to reach the outcome without hints and explain what it means. Record observed failures separately from opinions. For each pilot document the denominator, completion, time to first useful result and misinterpretations. Review support cost and accessibility with growth. Keep the interaction if it improves understanding, agency or recall. Remove it if it only delays the result.
