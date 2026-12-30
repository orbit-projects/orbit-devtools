# Architecture and boundaries

`orbit-devtools` is an optional local-development package. Its current utility, `ConfigWatcher`,
monitors one TOML-backed configuration section and submits validated changes through Core's
`Config.reload_section()` observer path. Applications that do not install and register the watcher
do not poll files.

The watcher validates its initial file but leaves the already-composed section unchanged. For later
edits it loads a bounded snapshot, checks that the file did not change during parsing, and asks Core
to apply the candidate atomically. Validation or observer rejection preserves the last accepted
configuration. Polling and file parsing run outside the application's event loop.

Core owns configuration contracts and application lifecycle. The watcher provides no filesystem
event subscription, remote configuration service, network endpoint, or distributed rollout. A local
file update is not a production configuration or secret-rotation system.
