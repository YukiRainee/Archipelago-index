# Agent notes

This is a fork of ionium-ap/Archipelago-index. Fork-only tooling
lives in `autoupdate/`: read `autoupdate/README.md` first (what runs, how to
add an apworld, what it refuses to touch).

Repo-specific working rules are in `CLAUDE.md` (how to add/update a world,
that `index.lock` is never hand-edited, and which files the upstream sync
owns). Read that too - this file only exists so harnesses that look for
`AGENTS.md` find their way there.

If `AGENTS.local.md` exists, read it too. It holds private notes for one machine, git
ignores it, and nothing in it belongs in a commit, an issue or a pull request.
