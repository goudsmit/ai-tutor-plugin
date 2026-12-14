# AI Tutor plugin

A plugin for Claude Code and Codex on macOS. Ask your assistant for a course,
and it writes the course as a Git repository, checks it, and hands it to the
AI Tutor app, which publishes it to your iCloud. The course then shows up in
AI Tutor on your iPhone, iPad, Mac and Apple TV.

Status: under construction. Nothing here is installable yet. Progress is
tracked in the AI Tutor app's epic (private repository, issue #157).

Planned contents:
- `skills/`: how to profile the learner, outline a course, write modules,
  validate them and publish.
- `bin/aitutor`: the signed and notarized command-line tool that validates
  courses and hands them to the app.
- `.claude-plugin/` and `plugin.json`: manifests for Claude Code and for
  Codex / ChatGPT desktop.

Requirements (planned): macOS, the AI Tutor app (TestFlight for now), and an
iCloud account.

Courses are stored in `~/Documents/AI Tutor Courses/` by default, one Git
repository per course.
