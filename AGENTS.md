# claude-hindsight-snapshots

Claude Code hook that snapshots active sessions to Hindsight via Haiku.

## Shipping

- Branch/PR policy: direct pushes to `main` are allowed (or open a PR).
- Pre-commit: `python3 -m unittest discover -s tests -v`, `python3 -m py_compile hooks/hindsight_snapshot.py`, `bash -n install.sh`, and `git diff --check`. Do not run the installer against the real home or write test memories to a live bank during shipping.
- Keep `README.md` behavior, configuration, tags, installation/upgrade instructions, and test commands in sync with hook or installer changes. Preserve Python 3.9+ support on macOS and Linux.
- Never stage `.env*`, credentials, real transcripts, private Hindsight hostnames/URLs, runtime logs/session state, `__pycache__/`, `*.py[cod]`, virtual environments, or coverage output.
- Suggested scopes: `hook`, `install`, `docs`, `test`, `ci`.
- CI: watch the `Tests` workflow (`.github/workflows/test.yml`) after pushing.
