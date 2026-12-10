# Contributing

Issues and pull requests are welcome. Please keep changes focused, include tests, and say in
the pull request what you changed and how you checked it.

Security problems: please do not open a public issue. Use **Security → Report a
vulnerability** on GitHub instead.

## How the repository is built

The files in `workflows/` are generated. Edit the Code node sources in `src/code/` (and the
generator in `scripts/build_workflows.py`), then rebuild:

```bash
python3 scripts/build_workflows.py
```

## Checks that CI runs

Needs Docker with Compose v2, Node 22 and Python 3.12.

```bash
node --test tests/unit/*.test.mjs          # Code node unit tests
python3 scripts/build_workflows.py --check # workflows/ matches src/
tests/harness/run.sh                       # fresh n8n, replays the 50 recorded events
```

A change that alters behaviour should come with a recorded event in `tests/events/` that
proves it. How the harness works: [docs/testing.md](docs/testing.md).

## New workflows or integrations

Open an issue first with the use case. Swapping a mock for a real service (Slack, Google
Sheets, HubSpot, ...) is described in [docs/import-guide.md](docs/import-guide.md).
