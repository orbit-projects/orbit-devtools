# Orbit DevTools: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Orbit DevTools is an unpublished `0.1.0` alpha package. CI builds a wheel and source distribution,
but does not install those artifacts or publish them. A passing source checkout matrix does not
verify artifact contents, provenance, or production configuration behavior.

Before a release:

- Align the version and dated changelog entry. Review Python 3.11–3.14 support, Core dependency
  bounds, Apache-2.0 metadata, and the files included in both distributions.
- Require the hosted Python 3.11–3.14 matrix on the release commit, including config-watcher tests,
  dependency audit, lint/format checks, strict typing, and wheel/source builds.
- Install the wheel and source distribution in clean environments with a compatible released Core
  version. Inspect their contents and metadata, then exercise the public `ConfigWatcher` lifecycle
  and Core reload-observer contract with a temporary local TOML file.
- Review file-size and polling bounds, off-event-loop parsing, serialized polls, initial-file
  behavior, observer rejection, sanitized error state, and shutdown cleanup. Treat write access to
  the watched file as configuration-changing authority; the content fingerprint is not a signature.
- Keep use local and opt-in. This package does not provide authenticated or distributed
  configuration, cross-instance rollout, file ownership checks, or secret rotation. Any future
  publishing workflow must verify package ownership and permissions and use provenance and
  short-lived credentials where supported.

Until artifact installation and publishing controls are verified, do not publish from a local
checkout or present this alpha as a production configuration service.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
