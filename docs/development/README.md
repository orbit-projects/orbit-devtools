# Development

From the package directory, install development dependencies and run the local checks:

```bash
python -m pip install -e '.[dev]'
pytest
ruff check src tests
ruff format --check src tests
mypy
```

The watcher tests cover validated reloads, observer vetoes, bounded off-loop file handling, same-size
content changes, atomic file replacement, and start/stop ownership. Tests do not establish behavior
on every filesystem or deployment platform. Report local commands, hosted CI, and any external
services separately.

## Contributions

Add focused regression coverage for behavior changes. Keep file-read bounds, cancellation-safe
shutdown, error redaction, and Core observer semantics accurate in the README and guides.
