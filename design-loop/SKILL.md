---
name: design-loop
description: Run a rigorous design iteration workflow that interviews for a goal and concrete reference, preflights render/tool access, extracts visual mechanisms into bar.md, then loops builder work through three fresh-context critics until all pass. Use when the user says "/design-loop", "design loop", "run the critic loop", "loop this against", or asks to compare and improve an artifact against a real-world bar/reference.
---

# Design Loop

Run four phases in order: interview, preflight, teardown, loop. Do not skip ahead. Do not start building during phases 1 to 3.

## Phase 1: Interview

Ask exactly these three questions together, then stop and wait:

1. What are you building, and how long or how big?
2. Name something that already does this brilliantly. A site, a video, a doc, anything I can open. If nothing comes to mind, say skip.
3. Any files I should work from? Design system, brand doc, script, existing draft.

If the user names something vague, such as "Apple's website" or "good SaaS design", push once for the specific page or file. Treat a vague bar as the most likely failure mode because the critic will invent the comparison and approve too early.

If the user says "skip" for question 2, propose three candidate bars, one line each explaining why. Wait for the user. If they do not answer and you are allowed to continue, take the hardest candidate bar.

## Phase 2: Preflight

Run this as a check, not a question. Before doing any work, report one block containing:

- Whether the bar was fetched now: screenshot the URL or read the file. If it is blocked or missing, say so and ask for another.
- Whether you can render our output: screenshots for a site, a filmstrip of frames for animation, or a PDF render for a doc. No render means no craft critic.
- Which generation tools the goal needs, such as image, video, or voice tools, and whether they are connected.
- Whether the input files exist, including `design-system.md`, brand docs, scripts, or existing drafts.

Then print:

- What is working.
- What is missing.
- Which critic goes blind if something is missing.

Never carry on quietly with a critic that cannot see.

## Phase 3: Teardown

Read the reference properly and write 5 to 7 visual or structural mechanisms to `bar.md`.

Write mechanisms, not adjectives. Each line must describe something a critic can verify by looking. Prefer examples like:

- headline is 5x body size, three type sizes total
- one accent color, used at most twice per screen
- motion always resolves in one direction
- nothing animates for under 400ms
- whitespace above the fold is at least 40% of the frame

Do not write vague claims like "feels premium". Show `bar.md` to the user before continuing.

## Phase 4: Loop

Split the goal into the smallest pieces that can be improved and judged on their own. Choose the pieces yourself. Keep it to three or four pieces unless told otherwise, because every extra piece multiplies the run.

For each piece:

1. Fan out a builder.
2. Fan out three critics with fresh context and no knowledge of how the builder worked.
3. Send any failed verdict back to the builder with the single biggest gap named.
4. Repeat until all three critics pass or the user stops the run.

### Critics

Write each critic's brief yourself, adapted to the specific goal. Do not reuse generic wording across different goals.

- **Brief critic**: judge against the stated goal only. Decide whether it does the thing. Ignore aesthetics.
- **System critic**: judge against `design-system.md` only. Check objective adherence.
- **Craft critic**: judge against `bar.md` and rendered output only. Put ours next to the reference with labels stripped, choose which is better, and name the single biggest gap.

### Loop rules

- Make critics harsh; praise is not useful.
- Make critics judge rendered output, never code. Reading implementation makes critics evaluate intent instead of result.
- Require binary verdicts, not scores. Scores drift upward every round.
- Require all three critics to pass.
- Avoid fixed round counts. The exit is winning or the user stopping the run.
- Keep a live progress page updated as work evolves: piece status, each critic's verdict, gap history, and round count.

## Cost and checkpoints

Do not report self-estimated token cost. It is unreliable. Show round count and elapsed pieces instead.

If the user names a ceiling, treat it as a checkpoint: pause and ask before continuing past it. Tell them plainly that the real brake is them watching and stopping the run.

## Failure modes to avoid

- Vague bar.
- Builder judging its own work.
- Soft critic.
- Fixed round count.
- Over-specifying, because every extra instruction removes a decision the model could make with its own judgment.
