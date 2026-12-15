# cursor-barrier

<!-- workflow:begin (written by luinbytes/workflow sync.py) -->
## Workflow

Work with pstack, as `~/.agents/AGENTS.md` says. If `~/.local/share/pstack` is missing, as in a cloud session, first run `git clone --depth 1 https://github.com/luinbytes/workflow /tmp/workflow && /tmp/workflow/install.sh`. Stop at a verified pull request: only Lu merges. This repo's values:

- Release and integration branch: `master`. Open PRs against `master`.
- Required CI checks: none.
- Local gate: `make && make test`. This is the bar until CI exists.
- Changelog: `CHANGELOG.md`.
<!-- workflow:end -->
