# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-02-25

### Changed

- Replaced `BigInt` with `parseInt(hex, 16)` for timestamp extraction — 48-bit values fit safely within `Number.MAX_SAFE_INTEGER` and this avoids unnecessary `BigInt` overhead.
- Removed unreachable `isFinite` guard (dead code after hex validation).
- Updated `package.json`: added `exports`, `sideEffects: false`, `engines`, improved keywords and description.
- Build script now runs `rollup -c` only; removed redundant `tsc` pre-step.
- Removed unused `@rollup/plugin-commonjs` and `@rollup/plugin-node-resolve` from build (library has no runtime dependencies).
- Upgraded all devDependencies to latest versions (`rollup` v4, `vitest` v3, `eslint` v9, `typescript-eslint` v8).
- Switched to ESLint v9 flat config with `typescript-eslint`.
- Added GitHub Actions CI workflow (Node 18/20/22, lint + test + build).

### Fixed

- `vitest.config.ts` had `globals: true` but tests used explicit imports — set `globals: false` for consistency.

### Tests

- Added edge case: max 48-bit timestamp (`ffffffffffff`).

## [0.1.1] - 2025-01-01

### Added

- Initial public release.
- `extractTimestampFromUuidV7(uuid)`: returns epoch milliseconds.
- `extractTimestampAsDate(uuid)`: returns a `Date` instance.
- `extractTimestampAsISOString(uuid)`: returns an ISO 8601 string.
