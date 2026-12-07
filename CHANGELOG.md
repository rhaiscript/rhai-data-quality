# Changelog

## Unreleased

- `excel_serial_to_iso(v, system)` in dates: converts serials from workbooks that use the 1904 date system (serial 0 is 1904-01-01) as well as the default 1900 system. The one-argument form is unchanged. Suggested in [discussion #1220](https://github.com/rhaiscript/rhai/discussions/1220).

## 0.7.0

- `jaro_winkler` and `same_domain` in data-quality: Jaro-Winkler similarity for matching names (0.0 to 100.0, the same scores as common implementations, with missing or empty text scoring 0.0), and a check that an email address is at an account's domain, as a second field before accepting a fuzzy match.

## 0.6.0

- Published as a Rust crate, `rhai-data-quality`. Each module is a Rhai package (`ContactsPackage`, `DatesPackage`, `NumbersPackage` and `TextPackage`), and `DataQualityPackage` has all four. Register one with `register_into_engine`, or with `register_into_engine_as` to use a namespace.
- The packages work in debug builds without raising Rhai's expression depth limits.
- Requires Rhai 1.25 or later.
- The test cases now run with `cargo test`, which replaces the separate test runner.

## 0.5.0

- `kebab_case`, `extract_hashtags_mentions` and `normalize_quotes` in text.

## 0.4.0 and earlier

See the [releases](https://github.com/rhaiscript/rhai-data-quality/releases).
