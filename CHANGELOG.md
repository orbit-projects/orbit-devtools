# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Document local workspace installation because Core and DevTools are not available on public PyPI.
- Add an optional lifecycle-managed watcher for one TOML-backed configuration section, with
  bounded file reads, off-event-loop parsing, and updates submitted through Core's atomic reload
  and observer path.
- Validate the initial file without replacing composed settings and expose sanitized failure state.
  The watcher is local polling support; it does not provide distributed configuration or secret
  delivery.
- Remove current publication status and source/manifest inventories from public documentation.
- Reduce the development guide to supported local checks and the actual watcher test scope.
