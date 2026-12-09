# research-assistant

A Claude Code plugin for long-running coding and research projects. It keeps a small
project memory in a `context/` folder, so each session starts where the last one ended.

- **Session start:** loads the project's context files and opens with a short recap of
  where you left off and the natural next step.
- **During the session:** answers directly for planning, architecture, debugging and
  status questions, and switches to Socratic questioning when you're writing code in
  your primary codebase or working through source material (or when you ask for it).
  It reads your code but doesn't edit the primary codebase.
- **Session end:** when you say "wrap up" (or similar), it drafts proposed updates to
  `context/_session-draft.md` for you to edit. When you say "apply", it writes them
  into the context files.

## Install

In Claude Code:

```
/plugin marketplace add <github-user>/research-assistant-plugin
/plugin install research-assistant@research
```

Then start a session from your project directory with `/research-assistant`, optionally
followed by a topic.

## The `context/` folder

The plugin looks for `context/state.json` in the current directory, or one level down
(e.g. `./research/context/`). If there isn't one, it offers to create the skeleton and
asks a few setup questions.

```
context/
  state.json          project name, primary codebase path, source material,
                      collaboration profile, last session date
  active.md           current topic status + pending work
  conventions.md      stable reference: architecture, harness, tests, git setup
  current_state.md    per-file / per-experiment snapshot of the codebase
  tangents.md         summaries of finished tangents (append-only)
  history/NN_*.md     closed phase chapters (append-only; read only when needed)
  _session-draft.md   end-of-session draft, written by the plugin, edited by you
```

The plugin never writes to `context/` mid-session; all changes go through the draft at
wrap-up. It never commits to git.

## License

MIT
