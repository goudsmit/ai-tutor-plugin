---
name: aitutor-continue
description: Continue a Course of One course the learner already has - bring back their exercise answers from their devices, judge them, update progress, adapt the plan, and add or revise lessons. Use when the learner asks how they are doing, wants feedback on answers they gave in the app, or wants the next or a changed lesson. macOS only.
---

# Continue a course

Courses live in `~/Documents/AI Tutor Courses/<course-id>/` (or
`~/AI Tutor Courses/` when Documents syncs with iCloud Drive), one Git
repository each. Ask which course if there is more than one.

Start as the `aitutor-course` skill does: check `aitutor version` (or the
plugin's `bin/aitutor` launcher) and read `aitutor guide`. Read
`profile.json`, `data/progress.json`, `data/modules.json` and the newest
files in `data/device/` before you suggest anything.

## Bring back what the learner did

1. Run `aitutor sync <folder> --json`. The app fetches the learner's
   submitted exercise answers from iCloud and writes new ones to
   `data/device/<time>-<run>.json`. A run that finds nothing new writes no
   file. `aitutor publish` does the same after publishing.
2. If it exits non-zero, tell the learner the error code and message and
   stop there: `not_signed_in` and `network` are for them to fix, exit 3
   means the app did not answer, and exit 4 means the command cannot run
   (see `docs/plugin-install.md`). "No new results" is only true when the
   command succeeded.
3. Commit the new files as they are. Never edit or delete files in
   `data/device/`; they are the record of what the learner submitted.

## Judge the answers

The app never grades. You do, against each exercise's stated evidence:

- For each submission, decide what it demonstrates for the lesson's
  objectives. Note whether it was independent (no hint or solution seen) or
  hinted; that matters more than a single right answer.
- Show the learner your judgement and the reason before you record it. They
  can disagree, and a correction is evidence too.
- Record the verdict in `data/progress.json` for that lesson (`Status`,
  `Evidence level`, `Last session`, `Review due`, `Next action`), with the
  evidence file and date in `Assessment notes`. Use the column values the
  guide lists.
- Update `profile.json` when the evidence changes what you know (a concept is
  known or not, confidence matched correctness or not), with the source and
  date. Do not overwrite what the learner reported; add the newer evidence.

Playback, opening a lesson or finishing a chapter is never evidence.

## Adapt

- Skip or compress what the learner showed they know. Add a short review or
  a prerequisite lesson where they struggled.
- Revise the outline when results diverge from it, and say why. Get the
  learner's agreement for a changed outline.
- Schedule spaced review: put a short retrieval question on earlier material
  at the start of the next lesson.

## Add or revise lessons

Write new lessons as in `aitutor-course` step 4. When revising a published
lesson, keep every chapter and exercise ID that is live (the guide and
`aitutor validate` report them). Add new IDs for new material.

Commit after each step, then ask before `aitutor publish <folder> --json`.
A publish also sends `data/progress.json`, so the learner's devices show the
assessed status of each lesson, and brings back new answers: commit
`.aitutor/published.json` and new `data/device/` files afterwards.
