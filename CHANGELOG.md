# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- First implementation: FFI bindings to the system libsqlite3 with a safe, contract-checked layer on top. Misuse (reading a column before `step`, binding index 0, double close, ...) stops on a contract violation.
- The package can be added with `fastc add` (version 0.2.0 in `fastc.toml`).
- API tests and contract tests in CI, run against the latest fastC release (cosign-verified) and against fastC main built from source, on Linux and macOS.

### Changed
- Requires fastC 1.5 or later: the FFI wrappers are marked `@panics(no_explicit)`, which fastC 1.4 and earlier cannot parse.
- README corrected: an earlier version said the implementation shipped in the fastC prelude; it did not.

## [0.1.0] - 2026-06-06

### Added
- Preview release with the planned public API documented in the README. This tag contains no code: `src/lib.fc` is comments only (see the correction in the release notes).

[Unreleased]: https://github.com/fastc-lang/fastc-core-sqlite/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/fastc-lang/fastc-core-sqlite/releases/tag/v0.1.0
