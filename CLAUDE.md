# Notes for Claude

This is a fork of ionium-ap/Archipelago-index. Fork-only tooling is in
`autoupdate/` (see `autoupdate/README.md`); don't edit upstream files except
`index/*.toml`, `index.lock`, and `index_homepage` in `index.toml` (it points at
this fork, and the sync workflow re-applies it).

When the user gives a link to an apworld (repo, release page, or .apworld URL) and
asks to add or update it:

1. `python autoupdate/add_apworld.py <link> --dry-run` and show the result.
   Pass `--asset`, `--version`, `--display-name` or `--home` if it asks for one.
2. If it looks right, run it again without `--dry-run`. That writes
   `index/<module>.toml` and the hash in `index.lock`.
3. Commit with `Add apworld: <module>`, then push to `origin main` once the user OKs it.

Deps: `pip install tomlkit requests packaging`. Never hand-edit `index.lock`.
Always go through the scripts so the sha256 is real.

If `CLAUDE.local.md` exists, read it too. It holds private notes for one machine, git
ignores it, and nothing in it belongs in a commit, an issue or a pull request.
