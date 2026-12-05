# Changelog

## 0.0.2 — 2026-12-05

First update since 0.0.1 (2025-11-19). The CLI's options, API calls and output format are unchanged.

### Changed

- **Node.js `>=22.12.0` is required** (was `>=20.0.0`). `yargs` 18 needs it; the `engines` field and README now say so (#23).
- **Runtime dependencies:** `openai` `^6.8.1` → `^7.63.0`, `dotenv` `^17.2.3` → `^18.0.10`, `p-limit` `^7.2.0` → `^7.3.3`, `yargs` `^18.0.0` → `^18.2.0`. `form-data` was removed: nothing imports it (dropped while adding knip, 339f162).
- Checked by running both versions against a local mock of the OpenAI API on the same video: `0.0.1` and `0.0.2` send the same requests (models, `response_format`, uploaded audio, language) and write an identical `mulmo_view.json`.

### Fixed

- `dotenv.config()` is called with `quiet: true`, so dotenv no longer prints its banner into the CLI output (#5).
- `fs/promises` is imported at the top level instead of with `await import()` (#5).

### Internal

- CI added (#2) and kept current (GitHub Actions versions, Node 24, least-privilege workflow permissions for CodeQL #8). jscpd and knip scanners added in warn mode (#18).
- `yarn typecheck` and `yarn lint` now cover `test/` as well (#20, #22).
- TypeScript 6.0.3, ESLint 10 (flat config with `@eslint/js` and `globals`), Prettier, and routine devDependency refreshes (#1, #3, #12, #15, #16, #17, #23, #24, #25).
- README: npm badge, MulmoCast-Slides recommendation and feature comparison.
