# Heron

Phishing detector for emails: it reads `.eml` messages, scores a few phishing
indicators (pressure keywords, suspicious links, brand impersonation, failed
SPF/DMARC, mismatched Reply-To) and gives each message a verdict:
`benign`, `suspicious` or `phishing`.

## Requirements

[uv](https://docs.astral.sh/uv/). It installs the right Python (3.12) by itself.

## Usage

Install heron and the dev tools with uv, then run it from the repository root:

```shell
uv sync                      # create .venv from uv.lock (heron + dev tools)

uv run heron data/samples                    # a whole folder of .eml files
uv run heron data/samples/prize-scam.eml     # a single message
uv run heron data/samples --json             # machine-readable output
uv run heron --help                          # all the options
```

Example output:

```
prize-scam.eml               phishing   score=9
```

## Status

Packaged (`pyproject.toml`, src layout, committed `uv.lock`), formatted and
linted (ruff), typed (mypy strict), with a pre-commit hook and an API
reference built from the docstrings by Sphinx
(`uv run sphinx-build -W docs docs/_build`).
