# Changelog

## 1.0.1

### Fixed

- Ignore repeated async submit calls while validation or submission is in progress.
- Keep async validation safe when fields are registered or unregistered during validation.

## 1.0.0

- Promote `1.0.0-rc.3` to stable. No API changes.
- Ship the `validasi-ui-guide` Agent Skill inside the package, discoverable with
  `dart run skills@ get`.

## 1.0.0-rc.3

### Fixed

- Object-array indexed fields now preserve their concrete generic value types when registered, rebuilt, migrated, and submitted through generated forms.

## 1.0.0-rc.2

### Fixed

- Object-array parent validation now reads reconstructed current values through `getValue()` in synchronous and asynchronous form and field validation, preventing stale errors after indexed edits.

## 1.0.0-rc.1

- Promote `0.1.0-dev.6` to release candidate. No API changes; the form
  management surface is considered stable for `1.0.0`.

### Changed

- Widened `test` dev constraint to `^1.24.0` (was `^1.31.0`) so the package
  resolves the latest `test` 1.x in any project.
- Bumped `validasi` dependency to `^1.0.0-rc.6`.

## 0.1.0-dev.6

### Changed

- `ValidasiForm`'s `schema` is now optional. When you pass your own `controller` (which already
  holds the schema), you no longer repeat `schema:` on the form. A dev-mode assertion enforces that
  at least one of `controller` or `schema` is provided. Backward compatible — passing both still
  works (the form ignores its `schema` when a `controller` is present, as before).

## 0.1.0-dev.5

### Added

- Auto-discovery of `formValidator` methods in generated schema classes
- Async validation support for individual fields with coordinated submit handling
- Static method requirement enforcement for cross-field validation

## 0.1.0-dev.4

### Breaking Changes

- `shouldUnregister` default changed from `true` to `false`. Field state (value, errors,
  dirty/touched) now persists across mount/unmount cycles by default. Set
  `shouldUnregister: true` on `ValidasiForm` or per-field to restore the old behavior.

### Added

- New comprehensive E2E tests: cross-field refinement rebuild cost, surgical rendering
  isolation, resource leak detection, behavior mismatch verification, and watch + form
  field interaction.
- `ValidasiFieldSignals` disposed-signal detection: read getters now throw a descriptive
  `StateError` with migration guidance when accessed after disposal.

### Fixed

- Async coordinator: `finally` block no longer writes `isValidating = false` to disposed
  signals (version check guard).
- Async coordinator: guard against timer firing after field unregister (disposed-signal
  check on all signal setters).
- `validate()`: only rebuilds widgets for fields whose error state actually changed
  (added `_fieldErrorsEqual` comparison in `_applyErrors`).
- `_distributeFormErrors`: now wraps writes in `batch()` and only clears fields that
  previously had errors but aren't in the new error set — preventing unnecessary
  SignalBuilder notifications.
- `clearAllErrors()` and `setInitialValues()`: wrapped in `batch()` for consistent
  signal notification batching.
- `ValidasiWatch.field`: removed redundant `SignalBuilder.dependencies` (auto-detection
  via `onSignalRead` is sufficient).

## 0.1.0-dev.3

### Breaking Changes

- `ValidasiTextFormField<T>` and `ValidasiParsedTextFormField<T, V>` are **removed**.
  Replaced by `ValidasiTextField<T, V>` + `ValidasiTextController`.
  Migration: replace `ValidasiTextFormField(field: ..., decoration: ...)` with
  `ValidasiTextField<T, String>(field: ..., builder: ...)`. See README for details.

### Added

- `ValidasiSchema<T>` integration: form controller and fields now work with `ValidasiSchema`
  and `ValidasiFieldReader` abstractions from validasi core.
- `ValidasiTextField<T, V>` — wraps `ValidasiFormField` with automatic
  `TextEditingController` lifecycle and form-value sync. Accepts an optional
  `ValidasiTextController` for programmatic control (clear, selection, etc.).
  Builder receives `(context, state, controller)` with zero `TextField`-API coupling.
- `ValidasiTextController` — a `TextEditingController` subclass for use with
  `ValidasiTextField`.

## 0.1.0-dev.2

- Updated `validasi` dependency to `^1.0.0-rc.2`.

## 0.1.0-dev.1

- Add `ValidasiFormController` with field signal management, dirty/touched state, migration/swap support.
- Add `FormValidator` — route `validate()` through form validator with error distribution.
- Add `setError()` with overwrite option, `clearErrors()`, `validateAsync()`.
- Add `shouldUnregister` option for field cleanup.
- Add disposal checks — methods throw `StateError` when disposed.
- Add async validation coordination and field disabling logic.
- Add support for indexed fields in validation framework.
- Add `getValues()` method for value retrieval.
- Improve docs and add comprehensive tests.

## 0.1.0-dev.0

- Initial development release.
