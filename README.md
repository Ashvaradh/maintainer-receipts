# Maintainer Receipts

A small, local-first command-line tool for turning a Git repository's commit history into a reproducible maintenance activity report.

**No network access. No GitHub token. No telemetry.** The tool reads the local Git history and writes JSON, CSV, or Markdown reports. It does not claim that commits are merged pull requests, independently reviewed contributions, downloads, adoption, or ecosystem impact.

## Why this exists

Open-source maintainers often need a concise, inspectable record of work performed over a period. `maintainer-receipts` makes the underlying Git evidence easier to review while keeping the report generation process local and transparent.

## Requirements

- Python 3.10+
- Git installed and available on `PATH`
- Run from any directory; point the command at a local Git working tree

## Install

From the repository root:

```bash
python -m pip install .
```

For development:

```bash
python -m pip install -e ".[dev]"
```

## Usage

Create a Markdown report for the last 90 days:

```bash
maintainer-receipts --repo . --since 90d --format markdown --output receipts.md
```

Create JSON:

```bash
maintainer-receipts --repo /path/to/repository --since 2026-01-01 --format json --output receipts.json
```

Create CSV:

```bash
maintainer-receipts --repo . --since 90d --format csv --output receipts.csv
```

Include author email addresses only when necessary:

```bash
maintainer-receipts --repo . --since 90d --include-email --output receipts.json
```

Print the report to standard output by omitting `--output`.

## What the report contains

- Repository path (local path supplied by the operator)
- Reporting window
- Commit count
- Commit hash, date, author name, subject, and changed-file count
- A note explaining the limits of Git-log evidence

Email addresses are omitted by default. Commit subjects and author names come from repository history and should be reviewed before sharing.

## Evidence limitations

This tool reports commits visible in the local Git history. It does **not** establish:

- whether a commit was made to a public repository;
- whether a commit belongs to a merged pull request;
- whether an author is an independent external contributor;
- package downloads, dependent repositories, users, or ecosystem impact;
- whether a contribution meets any programme's eligibility rules.

Do not use this report as a substitute for platform records or independent verification. Never edit the output to imply evidence that the underlying repository does not support.

## Privacy and security

- All processing is local.
- The tool does not make HTTP requests or contact third-party services.
- Email addresses are excluded unless `--include-email` is explicitly supplied.
- Review report contents before publishing: commit subjects and author names may contain sensitive information.
- Do not run this tool against repositories you are not authorised to inspect.

## Development

```bash
python -m pytest
```

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
