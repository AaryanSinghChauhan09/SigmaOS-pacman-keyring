# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `8543a72`)
- Add SECURITY.md (2026-12-02, `186127f`)
- Add docs directory (2026-12-02, `0a20d0e`)
- Add CHANGELOG.md (2026-12-02, `f0c8f2c`)
- Add missing component files (2026-11-30, `76e53ca`)
- add arch-keyring component (2026-11-30, `6b12dfa`)

### Fixed

- duration_since(UNIX_EPOCH).unwrap() -> unwrap_or_default (pre-epoch clock safety) (2026-12-08, `a463742`)

### Changed

- SigmaOS-native identity (renamed from arch-* variant) (2026-12-03, `35afa7f`)
- Write state atomically with owner-only permissions (2026-12-02, `0651f98`)
- Remove build artifacts from tracking and ignore target/ (2026-11-30, `a47ed5c`)
