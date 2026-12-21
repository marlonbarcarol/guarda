# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## 0.11.0 (2026-12-21)

## 0.10.0 (2026-12-14)

## 0.9.0 (2026-12-07)

## 0.8.0 (2026-11-30)

## 0.7.0 (2026-11-23)

## 0.6.0 (2026-11-16)

## 0.5.0 (2026-11-02)

## 0.4.0 (2026-10-26)

## 0.3.0 (2026-10-19)

## 0.2.0 (2026-10-05)

## 0.1.0 (2026-09-09)

- Updated every devDependency to its current latest: ESLint 10 (migrated to
  flat config), `@typescript-eslint` 8, TypeScript 6, Jest 30, ts-jest 29,
  Prettier 3, commitlint 21 and husky 9.
- Internal typing fixes surfaced by the stricter compiler: concrete key/value
  types for the in-memory `Map` in `customStorageMaker`, an explicit `rootDir`
  for the build, and `bundler` module resolution. No public API change.

### Initial release 0.0.1 (2022-01-30)
- Added storage creation from `localStorage/sessionStorage` with `storageOf`.
- Added storage custom in memory storage `customStorageMaker`.
