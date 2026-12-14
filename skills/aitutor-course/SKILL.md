---
name: aitutor-course
description: Create a new personal course for the learner and publish it to their iPhone, iPad, Mac and Apple TV through the Course of One app. Use when the learner asks to learn a subject, wants a course, curriculum or lessons made for them, or asks to put lessons on their devices. macOS only.
---

# Create a course

You write a course for one learner as a Git repository, check it with the
`aitutor` command, and publish it through the Course of One app on this Mac.
The app puts the lessons in the learner's iCloud, and they appear on every
device signed in to that Apple ID.

## Before you start

1. Run `aitutor version`. If the command is not found, run the launcher that
   ships with this plugin: `bin/aitutor` in the plugin folder (two levels up
   from this skill's folder). Exit 4 means the command cannot run on this
   machine (`command_missing`, `not_macos`): tell the learner what it says,
   point them to `docs/plugin-install.md` in the plugin, and stop.
2. Run `aitutor guide`. It prints the course format, module rules and quality
   bar for this version of the command. Follow it; where this skill and the
   guide differ on format, the guide wins.
3. Work in the course folder `aitutor init` creates. Never put a course in
   iCloud Drive.

## 1. Learn about the learner

Ask a few short questions, one or two at a time, and adapt to the answers:

- The goal: what they want to be able to do, for what real task, by when.
- What they already know and have done. Prefer a quick check over a
  self-rating: ask them to explain, predict, or take the first step on one or
  two concepts from the middle of the path, and move up or down from there.
  Offer "I don't know" and ask how sure they are (sure, unsure, guessing).
- Time: minutes per session and sessions per week. Default 10-20 minute
  lessons with optional depth.
- Context: devices, where they study (listening on a walk, reading at a
  desk), accessibility needs, and formats they want to try for each kind of
  task.
- How they usually study and where they get stuck.

Do not run a learning-style quiz (visual, auditory, kinesthetic or similar),
and do not choose instruction from a "style". Choose formats from the
content, the task and their context.

Keep what they told you apart from what you inferred. Record both in
`profile.json` with where it came from and the date.

## 2. Propose the outline and get approval

Map the subject's lasting concepts and their prerequisites to the goal.
Skip what the learner showed they know. Propose modules and lessons, each
with one goal the learner can demonstrate, and a rough session budget. Say
which choices are provisional. Write nothing else until the learner approves
the outline or changes it.

## 3. Create the repository

1. `aitutor init --id <course-id> --title "<title>" --json`. The course ID is
   short, lowercase and stable: lessons are published as `<course-id>.<module>`
   and learner state follows that ID.
2. Fill `profile.json`, `data/modules.json` and `data/progress.json` from the
   intake and the approved outline. Every lesson starts `Unassessed`.
3. Commit with a message that says what changed and why.

## 4. Write the lessons, one module at a time

For each lesson in outline order:

1. Read [the source rules](references/sources.md). Research every claim that
   can change (versions, prices, APIs, laws, current events) in live primary
   sources, and record them in the module as the guide describes.
2. Write `modules/<ID>/module.json` with `"status": "draft"`: 2-4
   objectives the learner can show, chapters written as spoken prose (short
   paragraphs, no code or URLs read aloud; put code in code blocks), and
   exercises with hints, a solution and the evidence that would show the
   objective was met. Keep hints and solutions out of the prompt.
3. Run `aitutor validate <folder> --module <ID> --json` and fix every error.
   Read the warnings and fix the ones that matter.
4. Review it as a reader and as a listener: objectives covered, examples
   right, every changing claim mapped to a source, length within the budget.
5. Set `"status": "ready"`, validate again, and commit.

Generate only the lessons the learner asked for. A first course can start
with the first few lessons and grow.

## 5. Publish when the learner says so

Ask before publishing. Then run `aitutor publish <folder> --json`.

- Exit 0: say which lessons are live and that they will appear on their
  devices, usually within a minute.
- Exit 1 with `issues`: fix them and try again.
- Exit 3 (`app_not_installed`, `launch_failed`, `timeout`): tell the learner
  what the error says. Do not try to publish another way.
- An `error.code` of `not_signed_in` or `quota_exceeded` is for the learner
  to fix in System Settings.

After a publish, commit `.aitutor/published.json` and any new files in
`data/device/` (the publish also brings back the learner's answers; commit
them unchanged). `published.json` records what is live and protects chapter
and exercise IDs: never rename or delete an ID the guide reports as live.

## Rules

- Listening, reading or generating content is never evidence that the learner
  learned something. Only their demonstrated work is, judged later with the
  `aitutor-continue` skill.
- Keep the learner's data in their course repository. Do not send it to other
  services.
- Report what you ran and what happened. If a step failed or was skipped, say
  so.
