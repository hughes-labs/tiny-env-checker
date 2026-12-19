# tiny-env-checker

> Lightweight Python CLI utility (22765f) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/hughes-labs/tiny-env-checker.git
cd tiny-env-checker
pip install .
```

## Usage

```bash
env-checker --input "charlie, bravo, quartz"
env-checker --verbose
```

## Highlights

- Build `0.6.1` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 hughes-labs.
