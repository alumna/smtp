# Changelog

## 0.2.2 - 2026-12-29

### Changed

- Updated `alumna` dependency to `v0.5.0`.

## 0.2.1 - 2026-12-28

### Fixed

- Updated `avant-lang/smtp` dependency to `v0.1.1` so applications importing both `alumna` (including `alumna.testing` / `Service` / `PeriodicJob`) and `alumna-smtp` compile cleanly across `spawn` boundaries.

## 0.2.0 - 2026-12-26

### Changed

- Complete rewrite from Crystal to Avant (`alumna_smtp.av`, `alumna_smtp/mailer.av`) built on `avant-smtp` (`v0.1.0`) and `alumna/backend` (`v0.4.0`).
- Immutable, thread-safe `SmtpMailer` (`const class`) with `build`, `from_env` (custom `prefix` support), `from_lookup`, safe read-only getters (`host()`, `port()`, `tls()`, `helo_name()`), `send`, and `to_mailer()`.
- Full feature parity with the Crystal version plus custom CA and mTLS client certificate support (`ca_file`, `client_cert`, `client_key`).
- 100% statement, function, and line coverage (25 unit + 6 real-STARTTLS integration assertions) and 100% mutation score.
