# Heron

Phishing detector for emails: it reads `.eml` messages, scores a few phishing
indicators (pressure keywords, suspicious links, brand impersonation, failed
SPF/DMARC, mismatched Reply-To) and gives each message a verdict:
`benign`, `suspicious` or `phishing`.

## Requirements

Python 3.11 or newer. No external dependencies.

## Usage

Until the package is installable, run it from the repository root with `src` on the path:

```shell
# a whole folder of .eml files
PYTHONPATH=src python3 -m heron data/samples

# a single message
PYTHONPATH=src python3 -m heron data/samples/prize-scam.eml

# machine-readable output
PYTHONPATH=src python3 -m heron data/samples --json

# all the options
PYTHONPATH=src python3 -m heron --help
```

Example output:

```
prize-scam.eml               phishing   score=9
```
