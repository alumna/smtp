# Alumna SMTP (`alumna-smtp`)

SMTP `Mailer` adapter for the [Alumna Backend Framework](https://github.com/alumna/backend) in Avant, built on [`avant-smtp`](https://github.com/avant-lang/smtp).

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
   - [From Environment (`from_env`)](#from-environment-from_env)
   - [With Explicit Arguments (`build`)](#with-explicit-arguments-build)
   - [With Custom Lookup (`SmtpMailer.from_lookup`)](#with-custom-lookup-smtpmailerfrom_lookup)
3. [TLS Modes & mTLS](#tls-modes--mtls)
   - [STARTTLS (default, port 587)](#starttls-default-port-587)
   - [Implicit TLS (port 465)](#implicit-tls-port-465)
   - [No TLS (port 25, local/trusted only)](#no-tls-port-25-localtrusted-only)
   - [Custom CA & mTLS Client Certificates](#custom-ca--mtls-client-certificates)
4. [Sending Mail & Plugging into Alumna](#sending-mail--plugging-into-alumna)
5. [Testing & Coverage](#testing--coverage)
6. [License](#license)

---

## Installation

Add `alumna_smtp` to `avant.toml`:

```toml
[dependencies]
alumna = { git = "https://github.com/alumna/backend.git", tag = "v0.4.0" }
alumna_smtp = { git = "https://github.com/alumna/smtp.git", tag = "v0.2.0" }
```

```avant
import alumna { Mail, MailError }
import alumna_smtp { SmtpMailer, TlsMode, build, from_env }
```

---

## Configuration

Invalid configuration fails fast with `MailError` during construction rather than waiting for `send`.

### From Environment (`from_env`)

Reads `<PREFIX>HOST` (required), `<PREFIX>PORT`, `<PREFIX>TLS` (`starttls` | `implicit` | `none`), `<PREFIX>USERNAME`, `<PREFIX>PASSWORD`, `<PREFIX>CA_FILE`, `<PREFIX>CLIENT_CERT`, and `<PREFIX>CLIENT_KEY`. Default prefix is `"SMTP_"`. Any optional variable set to `""` returns `MailError`.

```avant
smtp_mailer = from_env(prefix: "VDB_SMTP_") else e { panic(e.message()) }
mailer = smtp_mailer.to_mailer()
```

### With Explicit Arguments (`build`)

```avant
smtp_mailer = build(
  "smtp.example.com",
  port: 587,
  tls: TlsMode.starttls,
  username: "apikey",
  password: "secret"
) else e { panic(e.message()) }
```

### With Custom Lookup (`SmtpMailer.from_lookup`)

```avant
smtp_mailer = SmtpMailer.from_lookup((k: String) { env_map[k] }, prefix: "SMTP_") else e { panic(e.message()) }
```

---

## TLS Modes & mTLS

### STARTTLS (default, port 587)

Upgrades plain TCP via `STARTTLS` before `AUTH` and `MAIL FROM`; refuses to continue if the server omits `STARTTLS`.

```avant
m = build("smtp.example.com", tls: TlsMode.starttls) else e { panic(e.message()) }
```

### Implicit TLS (port 465)

```avant
m = build("smtp.example.com", tls: TlsMode.implicit) else e { panic(e.message()) }
```

### No TLS (port 25, local/trusted only)

Intended for local relays such as Mailpit; `AUTH` is unconditionally refused.

```avant
m = build("127.0.0.1", port: 1125, tls: TlsMode.none) else e { panic(e.message()) }
```

### Custom CA & mTLS Client Certificates

```avant
m = build(
  "mail.internal",
  ca_file: "/etc/ssl/private-ca.pem",
  client_cert: "/etc/ssl/client.pem",
  client_key: "/etc/ssl/client.key"
) else e { panic(e.message()) }
```

---

## Sending Mail & Plugging into Alumna

`SmtpMailer` is an immutable, thread-safe `const class`. Call `.to_mailer()` to obtain an `alumna.Mailer` handle interchangeable with `Mailer.memory()` in tests.

```avant
mailer = smtp_mailer.to_mailer()
mail = Mail.build(
  "Alumna <noreply@example.com>",
  ["a@example.com", "Bee <b@example.com>"],
  "Verify your email",
  "Open this link.",
  html: "<p>Open this link.</p>",
  reply_to: "reply@example.com"
) else e { panic(e.message()) }

mailer.send(mail) else err {
  puts("mail error: ${err.message()}")
}
```

---

## Testing & Coverage

```sh
avant test --coverage
avant test --mutate tests/test_unit.av
```

- **Unit suite** (`tests/test_unit.av`, 25 assertions) + **STARTTLS integration suite** (`tests/test_integration.av`, 6 assertions): **100% statement, 100% function, and 100% line coverage**, and **100% mutation score (3/3 killed)**.

---

## License

MIT — see [LICENSE](LICENSE).
