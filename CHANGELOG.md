# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `src/lib.fc` now re-exports the `regex` module from the fastC prelude, so the package can be added with `fastc add`, pinned by commit, and imported as `fastc_core_regex` (version 0.2.0 in `fastc.toml`). This is the first version with code.
- CI builds and runs the example against the latest fastC release (cosign-verified) and against fastC main built from source, on Linux and macOS, and fails if `src/lib.fc` has no code.

### Changed
- README corrected: the implementation is `mod regex` in the fastC prelude (since fastC 1.2); this repository is a facade over it.

## [0.1.0] - 2026-06-06

### Added
- Preview release with the planned public API documented in the README. This tag contains no code: `src/lib.fc` is comments only (see the correction in the release notes).

[Unreleased]: https://github.com/fastc-lang/fastc-core-regex/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/fastc-lang/fastc-core-regex/releases/tag/v0.1.0
