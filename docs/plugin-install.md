# Install

You need a Mac with macOS 27 or later, signed in to iCloud, and the same
Apple ID on the devices where you want your lessons.

## 1. Install the Course of One app

Course of One is in TestFlight for now. Open the TestFlight invitation on
your Mac, install the app, and open it once. Do the same on your iPhone,
iPad or Apple TV.

## 2. Install the plugin

### Claude Code

```bash
claude plugin marketplace add goudsmit/ai-tutor-plugin
```

```bash
claude plugin install aitutor@course-of-one
```

Inside a Claude Code session (2.1.275 or later) one command does both:
`/plugin install aitutor --marketplace goudsmit/ai-tutor-plugin`. On older
versions use `/plugin marketplace add goudsmit/ai-tutor-plugin`, then
`/plugin install aitutor@course-of-one`.

### Codex and the ChatGPT desktop app

```bash
codex plugin marketplace add goudsmit/ai-tutor-plugin
```

```bash
codex plugin add aitutor@course-of-one
```

In the ChatGPT desktop app you can install "aitutor" from the Plugins
directory instead. Codex does not put plugin commands on your PATH; the
skills run the plugin's `bin/aitutor` by its path.

## 3. Ask for a course

Start a new session in any folder and ask, for example:

> Make me a short course on keeping a sourdough starter alive. Three
> lessons of about 15 minutes, which I'll listen to while walking.

The assistant asks a few questions about your goal and what you already
know, proposes an outline, and writes the lessons once you agree. It asks
before publishing. After the publish, the lessons appear in Course of One on
your devices, usually within a minute.

Your course is a Git repository in `~/Documents/AI Tutor Courses/<course>`
(or `~/AI Tutor Courses/` when your Documents folder syncs with iCloud
Drive). Your answers to exercises come back into it when you ask the
assistant how you are doing.

## Troubleshooting

| Message | What to do |
| --- | --- |
| `command_missing` (`The aitutor command is not in this version of the plugin yet`) | Publishing is not available in this version. When a release adds it, update: `claude plugin update aitutor@course-of-one`, or in Codex `codex plugin marketplace upgrade` and add the plugin again. |
| `app_not_installed` | Install Course of One on this Mac (step 1). |
| `not_signed_in` | Sign in to iCloud in System Settings. |
| `timeout` | Open Course of One to see what it is doing, then try again. |
