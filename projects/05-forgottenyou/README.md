# 05 • ForgottenYou

[All projects](../../README.md) · [Engineering standards](../../docs/engineering.md) · [Build sequence](../../docs/first-builds.md)

## Memory radio

Turn a radio dial through a childhood decade. Play a short licensed clue, lock a guess, then open the context behind the sound.

### Implementation strategy

Use a seeded shuffle by pack version and locale. Pin question IDs for the round. Predecode only the next sound. Stop the previous audio node before playing another. Provide equivalent descriptive clues with no answer in accessible filenames.

### Failure rehearsal

Replay a round with the same seed after a pack update. The frozen round stays consistent. A missing clip offers a text clue without losing a turn.

## Product specification

## Which childhood sounds do you still recognise?

Choose a region, language and childhood decade. Play ten illustrated or audio questions, skip unfamiliar ones and reveal the story behind each answer.

## Core record

promptId · region · era · asset · transcript · choices · answerId · source

## Rules for the first release

Draw without replacement from reviewed regional packs. Score correct answers over attempted questions, displaying skips. Present as nostalgia trivia only.

## Acceptance scenarios

Seven right and two skips in ten gives 7/8. All skips produce no score. A disputed answer can be reported by ID.

## Sharing and pilot measurement

Share a spoiler-free decade badge. Measure pack completion. Count one successful outcome per eligible session. Record when users abandon the flow and ask what they expected to see.

## Beyond the pilot

Add community-curated schoolyard games with regional variants.

## Engineering and operations

Use TypeScript for a scheduled import or reviewed editorial build. Store the source catalogue separately from public records. Each record needs a stable ID, source URL, applicable period, retrieved date, licence, reviewer and revision. Distinguish missing, suppressed and observed zero. Block publication until source permissions and coverage are documented.

Serve a versioned manifest and compact JSON files partitioned by place, year or topic. Resolve searches locally where possible. A detail view links to the exact evidence. Display coverage limits before selection. Show the last verified edition during outages and disable claims that have passed their review deadline.

Publish a staging edition, compare counts and values against the previous one and manually sample records before switching the manifest. Keep the prior edition for rollback. Offer corrections by record ID. Budget first for data rights and editorial review. Ship the smallest documented collection before expanding coverage.

## Release checklist

1. Build the smallest complete flow with clearly labelled sample inputs. Verify the rules using the acceptance scenarios above.

2. Test empty, invalid and missing inputs. Preserve valid work after a recoverable failure. Give a clear next action and support keyboard navigation, large text, reduced motion and a narrow mobile screen.

3. Run a supervised pilot. Record whether people can answer “Which childhood sounds do you still recognise?” without coaching. Review incorrect interpretations before adding features.

4. Verify export or sharing permissions, test rollback and assign someone to review errors after launch. Pause publication for a privacy leak, misleading result or unresolved rights issue.
