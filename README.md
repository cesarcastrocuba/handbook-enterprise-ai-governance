# Enterprise AI Governance Handbook

A vendor-neutral guide to AI at enterprise level: strategy and value, portfolio, governance, risk and regulation, shared platforms and agents, assurance and evolution.

## Overview

- Contributor rules: [`AGENTS.md`](AGENTS.md).
- Licensing and attribution: [`NOTICE.md`](NOTICE.md).
- Canonical manuscript sources live under `manuscript/`.

## Development and checks

Install the pinned toolkit in a local virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
make check
```

`make check` validates the book descriptor, reading order, and cross-references.
`make full` additionally renders and verifies all editions locally.
