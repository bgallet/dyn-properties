# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/).

`dyn-properties` and `dyn-properties-derive` are always released together at
the same version.

## [0.1.0] - 2026-12-18

Initial release.

- `#[derive(DynProperties)]` with `#[default(...)]`, `#[required]`,
  `#[range(...)]`, `#[len(...)]` and `#[opaque]` field attributes.
- `Duration` fields written as human-friendly strings such as `"5s"` or
  `"1h30m"`, parsed with `awhile`.
- `parse_duration`, with its own opaque `DurationError` so the underlying
  parser can change without a breaking release.
- Nested config structs, `Option<T>` fields, and `Vec`/map/set fields.
- `PropertyWatcher`: thread-based hot reload, keeping the last good value when
  a reload fails, with change subscriptions.
- `dyn_properties::tokio::PropertyWatcher` (`tokio` feature): tokio-native
  hot reload with `tokio::sync::watch` notifications.
- `Toml` (`toml` feature) and `Json` (`json` feature) formats, plus the
  `Format` trait for your own.

[0.1.0]: https://github.com/bgallet/dyn-properties/releases/tag/v0.1.0
