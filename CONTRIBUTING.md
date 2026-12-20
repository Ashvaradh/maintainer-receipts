# Contributing

Thank you for considering a contribution.

## Principles

- Keep the tool local-first and free of telemetry.
- Do not add network access or credential collection.
- Keep output claims strictly tied to evidence available in local Git history.
- Preserve privacy-by-default behaviour.
- Add tests for behaviour changes.

## Development

1. Create a virtual environment.
2. Install development dependencies with `python -m pip install -e ".[dev]"`.
3. Run `python -m pytest`.
4. Submit a focused pull request describing the change and its tests.

Please do not include personal data, private repository content, access tokens, or confidential information in issues or pull requests.
