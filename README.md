# Course of One plugin

A plugin for Claude Code and Codex on macOS. Ask your assistant for a
course, and it writes the course as a Git repository, checks it, and hands
it to the Course of One app, which publishes it to your iCloud. The course
then shows up in Course of One on your iPhone, iPad, Mac and Apple TV. When
you ask how you are doing, your exercise answers come back from your devices
and the assistant judges them and adapts the course.

Status: under construction. The skills and manifests are here; the signed
`aitutor` command is not yet, so publishing does not work from an install
of this repository yet.

```bash
claude plugin marketplace add goudsmit/ai-tutor-plugin
```

```bash
claude plugin install aitutor@course-of-one
```

Codex: `codex plugin marketplace add goudsmit/ai-tutor-plugin`, then
`codex plugin add aitutor@course-of-one`. Full steps, requirements and a
first prompt: [docs/plugin-install.md](docs/plugin-install.md).

## Contents

- `skills/aitutor-course`: learn the learner's goal and level (no
  learning-style quiz), agree an outline, create the course repository,
  write and check lessons one at a time, publish when asked.
- `skills/aitutor-continue`: bring back exercise answers from devices, judge
  them, update progress, adapt and add lessons.
- `bin/aitutor`: runs the signed and notarized `aitutor` command in
  `libexec/`. The command validates courses and hands them to the app; it
  prints the authoring rules with `aitutor guide`.
- `.claude-plugin/` (Claude Code) and `plugin.json` with
  `.agents/plugins/marketplace.json` (Codex): manifests and marketplaces.

Courses are stored in `~/Documents/AI Tutor Courses/` by default, one Git
repository per course, and never in iCloud Drive.
